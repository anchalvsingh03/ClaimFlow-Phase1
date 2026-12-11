# ClaimFlow (Release 1.0) — System Design Document

**Project:** ClaimFlow — Claims Management System (Release 1.0)  
**Client:** Sahyadri General Insurance Company Limited, Pune  
**Author:** Garvesh (Java Full Stack Team)  
**Date:** 11 December 2026  
**Tech Stack:** Java 21, Spring Boot 3, Spring Security, Spring Data JPA, PostgreSQL (Flyway), Redis, RabbitMQ, React 18 (TypeScript), Docker, GitHub Actions, Render  
**Scope:** Own-Damage (OD) Motor Claims for Private Cars and Two-Wheelers  

---

## 1. Organisation

The system is architected as a **multi-tenant (multi-company)** platform capable of supporting multiple insurance companies on a single deployment, with **Sahyadri General Insurance Company Limited** onboarded as the first tenant.

### Design & Isolation Rules
- **Tenant Scoping:** Every domain table (`branches`, `users`, `policies`, `claims`, `claim_assessments`, `claim_documents`, `claim_stage_history`, `claim_number_sequences`) carries a mandatory `organisation_id` foreign key.
- **Context Resolution:** The authenticated user's `organisation_id` is extracted strictly from the Spring Security JWT context—never trusted from client request payloads or query parameters.
- **Cross-Tenant Protection:** Any attempt to read or modify a record belonging to another organisation returns **`404 Not Found`** (not `403 Forbidden`) to avoid leaking record existence. This is verified via automated integration tests.
- **No Physical Deletion:** Records are never hard-deleted. Entities use `status` (`ACTIVE`, `INACTIVE`) and immutable audit columns.

### Schema: `organisations`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | PK | Unique organisation identifier |
| `code` | `VARCHAR(20)` | UNIQUE, NOT NULL | Short tenant code (e.g., `SGI`) |
| `name` | `VARCHAR(150)` | NOT NULL | Registered name of the insurer |
| `currency` | `VARCHAR(3)` | NOT NULL, DEFAULT `'INR'` | Single currency for Release 1.0 |
| `timezone` | `VARCHAR(50)` | NOT NULL, DEFAULT `'Asia/Kolkata'` | Single timezone for Release 1.0 |
| `status` | `VARCHAR(20)` | NOT NULL, DEFAULT `'ACTIVE'` | `ACTIVE` / `INACTIVE` |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Record creation timestamp |

---

## 2. Branch

Each organisation operates across multiple branches. Sahyadri General Insurance has **9 branches** across Western Maharashtra and Goa, with Pune and Kolhapur policies included in the initial dataset.

### Design & Scoping Rules
- **Hierarchy:** Every branch belongs to one `organisation_id`.
- **Canonical Branch Mapping:** Legacy policy CSV exports contain inconsistent branch labels (`PUNE`, `Pune-1`, `PNQ`, `KOLHAPUR`, `KOP`). During background policy import, all variants are normalized to canonical branch codes (`PNQ`, `KOP`, etc.) stored in `branches`.
- **Operational Boundary:** Policies, claim number sequences, surveyor pools, and user assignments are scoped to `branch_id`. Every claim change logs the acting user's `branch_id` for regulatory audit.

### Schema: `branches`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | PK | Unique branch identifier |
| `organisation_id` | `UUID` | FK → `organisations(id)`, NOT NULL | Tenant identifier |
| `code` | `VARCHAR(10)` | NOT NULL, UNIQUE (`organisation_id`, `code`) | Canonical code (e.g., `PNQ`, `KOP`) |
| `name` | `VARCHAR(100)` | NOT NULL | Branch display name |
| `region` | `VARCHAR(100)` | NULLABLE | Region / State (e.g., Western Maharashtra) |
| `status` | `VARCHAR(20)` | NOT NULL, DEFAULT `'ACTIVE'` | `ACTIVE` / `INACTIVE` |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Record creation timestamp |

---

## 3. User Roles

Access control combines **Role-Based Access Control (RBAC)**, **Branch Scoping**, and **Record-Level Ownership** (for Surveyors), enforced at the API and service layers via Spring Security.

### Role & Permission Matrix
| Role | Data Scope | Key Permissions | Approval Limit (INR) |
| :--- | :--- | :--- | :--- |
| `ADMIN` (Administrator) | Organisation-wide | Manage users, branches, depreciation tables, approval limits | N/A |
| `HEAD_OF_MOTOR_CLAIMS` | Organisation-wide | Approve high-value claims above Claims Manager limit; view all claims | **Above ₹2,00,000** |
| `CLAIMS_MANAGER` | Assigned Branch(es) | Approve claims within limit; add late-reporting override note (>7 days from loss); view branch claims | **Up to ₹2,00,000** |
| `CLAIMS_OFFICER` | Assigned Branch(es) | Register claims, verify documents, assign surveyors, approve within limit | **Up to ₹50,000** |
| `SURVEYOR` (Staff & Empanelled) | **Assigned Claims Only** | View *only* assigned claims; upload inspection photos/notes; submit part-wise assessment | None |
| `FINANCE` | Organisation-wide | View approved amounts, Claim Approval Notes, and complete audit history | None (Read / Audit) |
| `VIEWER` (Branch Heads) | Assigned Branch(es) | Read-only access to branch claims and operational reports | None (Read-only) |

### Security & Governance Controls
1. **Strict Surveyor Isolation:** Empanelled surveyors are external to the company. All queries for `ROLE_SURVEYOR` enforce `assigned_surveyor_id = current_user_id`. Requesting an unassigned claim returns `404 Not Found`.
2. **Maker-Checker Rule:** A user cannot approve a claim on which they recorded the assessment (`claim.assessed_by != current_user_id`), enforced in the approval service.
3. **Branch Assignment:** Users are linked to one or more branches via a `user_branches` join table.
4. **PII Protection:** Insured names, mobile numbers, and identity numbers are never written to application logs, test fixtures, or error responses.

---

## 4. Claim Numbering

Regulatory audit requires claim numbers to be **strictly sequential per branch and financial year**, with **zero gaps and zero duplicates**, even when 20+ claims are registered simultaneously in the same branch.

### Number Format
`CLM-{BRANCH_CODE}-{FY}-{6_DIGIT_SEQ}`  
*Example:* `CLM-PNQ-2627-000001` (Pune branch, Financial Year 2026–27, Sequence 1)

### Gapless & Concurrency-Safe Allocation Strategy
PostgreSQL `SERIAL` / `SEQUENCE` objects are **not** used because rolled-back transactions create sequence gaps. Instead, allocation uses a dedicated counter table with **pessimistic row-level locking**:

1. **Counter Table (`claim_number_sequences`):**
   - Columns: `organisation_id`, `branch_id`, `financial_year` (`VARCHAR(7)`, e.g., `2026-27`), `last_sequence` (`BIGINT`, default `0`).
   - Unique Constraint: `(organisation_id, branch_id, financial_year)`.
2. **Transactional Allocation Flow:**
   - Execute all registration validations first (policy in force on date of loss, cover type != TP-only, vehicle registration matches policy, 7-day late reporting check).
   - Acquire a row lock inside the registration transaction:

         SELECT last_sequence
         FROM claim_number_sequences
         WHERE organisation_id = :orgId
           AND branch_id = :branchId
           AND financial_year = :fy
         FOR UPDATE;

   - Increment `last_sequence = last_sequence + 1`, update the counter row, and insert the `claims` record within the **same database transaction**.
   - On any failure or rollback, the transaction reverts cleanly and releases the lock—ensuring zero gaps.
3. **No-Delete Preservation:** Claims registered by mistake are transitioned to `CANCELLED` with a mandatory reason and **retain their assigned claim number**.

---

## 5. Stage Sequence

Every claim progresses through a **backend-enforced state machine**. No stage can be skipped via the UI or direct API requests.

### Lifecycle Diagram

    REGISTERED
       │
       ▼
    SURVEY_ASSIGNED
       │
       ▼
    INSPECTED
       │
       ▼
    ASSESSED  ──(All mandatory documents required to exit)──┐
       │                                                    │
       ├──────────────────┐                                 │
       ▼                  ▼                                 │
    APPROVED           REJECTED (Fixed reason + note)       │
       │                  │                                 │
       ▼                  │                                 │
    REPAIRED              │                                 │
       │                  │                                 │
       ▼                  │                                 │
    SETTLED               │                                 │
       │                  │                                 │
       ▼                  ▼                                 │
    CLOSED  ◄─────────────┘
       │
       └──► (Within 30 days, with reason) ──► REOPENED

*(Note: A claim registered in error may transition to `CANCELLED` with a mandatory reason prior to `SETTLED`, preserving its claim number.)*

### Allowed Transitions & Guard Rules
| Current Stage | Allowed Next Stage(s) | Backend Guard Conditions |
| :--- | :--- | :--- |
| *(New)* | `REGISTERED` | Policy active on date of loss (`00:00` start to `23:59` end); Cover ≠ TP-only; Reg No. matches policy; Reported within 7 days of loss (or Claims Manager override note provided). |
| `REGISTERED` | `SURVEY_ASSIGNED`, `CANCELLED` | Surveyor belongs to the same branch; system recommends the surveyor with the fewest open claims. |
| `SURVEY_ASSIGNED` | `INSPECTED`, `CANCELLED` | Only the assigned surveyor can mark `INSPECTED`. Reassignment preserves prior notes and photographs. |
| `INSPECTED` | `ASSESSED`, `CANCELLED` | Part-wise estimate, depreciation, and excess calculated server-side in exact decimal/paise (rounded to nearest rupee at the end). Claim is stopped and flagged if payable > IDV or repair > 75% of IDV. |
| `ASSESSED` | `APPROVED`, `REJECTED` | All required documents (e.g., Driving Licence, RC) must be uploaded and MIME-verified (max 10 MB/file). Approver must have sufficient monetary limit and `approver != assessor`. Rejection requires a fixed reason code + free-text note. |
| `APPROVED` | `REPAIRED` | Garage repair completed and final bill recorded. |
| `REPAIRED` | `SETTLED` | Approved amount finalized for Finance; Claim Approval Note generated. |
| `SETTLED` / `REJECTED` | `CLOSED` | Final closure recorded with timestamp. |
| `CLOSED` | `REOPENED` | Permitted **only within 30 calendar days** of `closed_at` with a mandatory reopen reason. |

### State Enforcement & Audit History
- **Server-Side Validation:** All transitions pass through `ClaimStageStateMachine`. Disallowed transitions are rejected with `422 Unprocessable Entity`.
- **Immutable Audit Trail (`claim_stage_history`):** Every transition writes an append-only row capturing `claim_id`, `from_stage`, `to_stage`, `changed_by`, `branch_id`, `reason`, and `changed_at`.

---

## 6. Open Questions & Design Assumptions

Client open points from BRD Section 15 that impact Release 1.0 design are documented below with explicit design assumptions until client confirmation:

| # | Open Question (BRD Sec. 15) | Client Owner | Status / Design Assumption |
| :--- | :--- | :--- | :--- |
| 1 | What happens when the garage's final bill differs from the assessment? | Vinod Shetty | **Assumed:** Record `final_bill_amount` separately at `REPAIRED` and show variance against `assessed_amount`. Trigger re-approval only if the final bill exceeds the approved amount; otherwise Finance views both figures. |
| 2 | How is painting split between material and labour when the bill does not show it? | Vinod Shetty | **Assumed:** Per BRD Sec 11.3, apply 50% depreciation on the material share, taken as **25% of the total painting bill** (12.5% effective depreciation on total painting); remaining 75% (labour) has 0% depreciation. |
| 3 | Where does voluntary excess come from (not present in policy CSV)? | S. Bhosale / H. Gokhale | **Assumed:** Default `voluntary_excess = 0` on policy load, with an editable field during assessment (audited) if specified on the policy document. |
| 4 | How is the 2-claims/year limit on Zero-Depreciation counted? | S. Bhosale | **Assumed:** Count non-cancelled, non-rejected OD claims registered under the same `policy_id` within the current policy period (`start_date` to `end_date`). |
| 5 | How is engine capacity determined for compulsory excess (not in CSV)? | Archana Kale | **Assumed:** Capture `engine_cc_band` (`TWO_WHEELER`, `CAR_UP_TO_1500CC`, `CAR_ABOVE_1500CC`) at claim registration/assessment to apply ₹100 / ₹1,000 / ₹2,000 compulsory excess. |
| 6 | Which row is authoritative when a policy appears twice with different dates in the CSV? | H. Gokhale | **Assumed:** Retain the row with the latest `end_date` (treating `/R1` renewals as distinct policy records) and log duplicate conflicts in the import row report for Finance sign-off prior to final load. |
| 7 | Is "Head of Motor Claims" a separate role or mapped to Administrator? | S. Bhosale | **Assumed:** Modeled as a dedicated role (`HEAD_OF_MOTOR_CLAIMS`) to keep high-value approvals (> ₹2,00,000) separated from system administration. |
