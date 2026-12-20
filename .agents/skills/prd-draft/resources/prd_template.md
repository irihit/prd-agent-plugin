# PRD: [Product / Feature Name]

## Document Metadata

| Field | Value |
| :--- | :--- |
| **Document ID** | `PRD-YYYY-XXX` |
| **Version** | `0.1 (Draft)` |
| **Status** | `Draft` / `Ready for Goldfish Review` / `Approved` |
| **Author (Owner)** | [Name & Role] |
| **Approvers** | [Business Owner / Engineering Lead / Security & Ops Lead] |
| **Source Brief** | `[requirements_brief.md](./requirements_brief.md)` |
| **Last Updated** | `YYYY-MM-DD` |

### Glossary
> Define every domain term, internal acronym, and policy code so a zero-context reader can understand this PRD unambiguously without external knowledge.

| Term / Acronym | Definition |
| :--- | :--- |
| [Term 1] | [Unambiguous definition] |
| [Acronym 2] | [Full name and exact meaning within this system] |

---

## 1. Executive Summary & Business Requirements

### 1.1 Background & Problem Statement
[Concise summary of the current workflow pain, root cause, and cost of inaction.]

### 1.2 Business Requirements (`BR-xxx`) & Success Metrics (KPIs)

| ID | Business Requirement | Metric (KPI) | Baseline | Target | Evaluation Window & Measurement Method |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `BR-001` | [Desired business outcome] | [Quantified KPI] | [Current value] | [Target value] | [Method / timeframe] |
| `BR-002` | [Desired business outcome] | [Quantified KPI] | [Current value] | [Target value] | [Method / timeframe] |

### 1.3 Counter-Metrics (Quality & Control Guardrails `CM-xxx`)

| ID | Counter-Metric | Guardrail Threshold | Measurement Method |
| :--- | :--- | :--- | :--- |
| `CM-001` | [e.g., Post-export defect / error rate] | `< 0.5%` | [Monthly audit log] |

---

## 2. Stakeholders, Personas & Access Control (RBAC)

| Persona ID | Role Name | Responsibilities | Permission Scope | Estimated Users / Peak Concurrency |
| :--- | :--- | :--- | :--- | :--- |
| `P-01` | [Primary Operator] | [Core task] | Own records only | 120 users / 30 concurrent |
| `P-02` | [Reviewer] | [Core task] | Team records | 15 users / 8 concurrent |
| `P-03` | [System Admin] | [Core task] | Full read / export | 3 users / 2 concurrent |

---

## 3. Scope, Non-Goals & Release Phasing

### 3.1 Phasing
- **MVP (Phase 1 — In Scope)**:
  - [Capability 1] (Maps to `BR-001`)
  - [Capability 2] (Maps to `BR-002`)
- **Phase 2+ (Deferred — Excluded from This PRD)**:
  - [Deferred capability] (Deferral rationale: [Reason])

### 3.2 Explicit Non-Goals (Out of Scope)
- [Non-Goal 1] — Rationale: [Why excluded]
- [Non-Goal 2] — Rationale: [Why excluded]

---

## 4. System Context & External Interfaces

### 4.1 System Context Diagram (C4 Level 1)

```mermaid
flowchart LR
    User["P-01: Primary Operator / P-02: Reviewer"]
    Admin["P-03: System Admin"]

    subgraph Boundary["Target System Boundary: [System Name]"]
        Core["Web Application & API"]
    end

    ExtIdP["External System: Enterprise IdP (SSO)"]
    ExtDownstream["External System: Legacy Warehouse System"]

    User -->|"Submit & Review (HTTPS / JSON)"| Core
    Admin -->|"Configure & Export Audit Logs (HTTPS / JSON)"| Core
    Core -->|"SSO Auth & Org Attributes (OIDC / HTTPS)"| ExtIdP
    Core -->|"Scheduled Batch Sync (SFTP / CSV)"| ExtDownstream
```

### 4.2 External Interface Contracts (`IF-xxx`)

| ID | External System | Direction | Protocol / Format | Cadence | Timeout / Retry / Idempotency & Failure Handling |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `IF-001` | [Enterprise IdP] | Bidirectional | OIDC / HTTPS | On login | 10s timeout; fail closed (no local password fallback) |
| `IF-002` | [Legacy Warehouse System] | Outbound | SFTP / CSV (UTF-8) | Nightly 01:30 UTC | 3 retries with exponential backoff; alert ops; idempotent re-run |

---

## 5. User Stories, Exception Flows & State Machine

### 5.1 User Stories (`US-xxx`)

| ID | Persona | Story (As a..., I want..., so that...) | Parent `BR` | Phase |
| :--- | :--- | :--- | :--- | :--- |
| `US-001` | `P-01` | As a [role], I want [action], so that [measurable value]. | `BR-001` | MVP |

### 5.2 Core Workflows (Happy Path & Exception Paths)
- **Happy Path**: [Step 1 -> Step 2 -> Step 3]
- **Exception Paths**:
  - **E-01 (Invalid Input / Boundary Breach)**: [Exact error code and UI/API behavior]
  - **E-02 (Duplicate Submission / Concurrent Update)**: [Idempotency and optimistic locking behavior]
  - **E-03 (External Dependency Failure / Timeout)**: [Fallback, data preservation, retry policy]
  - **E-04 (Reviewer Absence / Org Transfer)**: [Delegation, escalation, and audit trail]

### 5.3 State Machine (Permitted & Forbidden Transitions)

| Current State | Event | Next State | Allowed Role | Guard Conditions / Prohibitions |
| :--- | :--- | :--- | :--- | :--- |
| `Draft` | Submit | `PendingReview` | `P-01` | All mandatory fields valid; quantity > 0 |
| `PendingReview` | Approve | `Approved` | `P-02` | Self-approval forbidden; optimistic lock match |
| `Approved` | Edit | *(Forbidden)* | All roles | Direct mutation forbidden (HTTP `409`; reversal workflow only) |

---

## 6. Functional Requirements (`FR-xxx`)

> **ISO/IEC/IEEE 29148:2018 Rules**:
> - One capability per ID (**Singular**). Split compound statements.
> - Pair every requirement with deterministic boundary values, Given-When-Then acceptance criteria (`AC-xxx`), and a verification method.

### `FR-001`: [Requirement Title]
- **Traceability**: `BR-001`, `US-001`
- **Priority / Phase**: `Must (MVP)` / `Should (Phase 2)`
- **Requirement Statement**:
  - The system SHALL [concrete behavior, trigger, constraints, and boundary conditions].
- **Boundary Values & Validation Rules**:
  - [e.g., Order quantity MUST be an integer between `1` and `10,000`; `0`, negative values, or non-integers return HTTP `400` (`ERR_INVALID_QUANTITY`).]
- **Acceptance Criteria (`AC-xxx`)**:
  - `AC-001-1` (Happy Path): **Given** [precondition], **When** [action], **Then** [observable output & persisted state].
  - `AC-001-2` (Boundary / Error): **Given** [out-of-bounds input], **When** [action], **Then** [rejection error code & audit log].
- **Verification Method**: `Automated Integration Test` / `Manual UAT`

---

## 7. Non-Functional Requirements (`NFR-xxx`)

| ID | Category | Deterministic Requirement Statement | Scope | Verification Method |
| :--- | :--- | :--- | :--- | :--- |
| `NFR-001` | Performance | Under peak load (100 RPS), standard APIs SHALL respond within P95 <= 800 ms and P99 <= 2.0 s (timeout 30 s). | All Web APIs | Load Test |
| `NFR-002` | Availability & DR | Business-hours availability (Mon–Fri 08:00–21:00 UTC) >= 99.5%; RTO <= 4 h; RPO <= 15 m. | Production | Monitoring & DR Drill |
| `NFR-003` | Security & AuthZ | Mandatory OIDC SSO, least-privilege RBAC, TLS 1.3 in transit, AES-256 at rest, zero PII in application logs. | All Components | Security Audit |
| `NFR-004` | Audit Logging | Record actor, role, timestamp (UTC), target ID, and before/after diff in tamper-evident WORM storage for 7 years. | Audited Events | Integration Test & Audit |
| `NFR-005` | Observability | Alert operations within 5 minutes when 5xx error rate > 1% (over 5 min) or any scheduled batch job fails. | Production | Alerting Test |

---

## 8. Constraints, Assumptions & Dependencies (`CON-xxx`)

| ID | Category | Description | Source |
| :--- | :--- | :--- | :--- |
| `CON-001` | Budget / Staffing | MVP budget cap [amount], engineering team [headcount], hard launch date `YYYY-MM-DD`. | `requirements_brief.md` |
| `CON-002` | Compliance | Regional data residency [region]; zero PII sent to training-enabled external AI APIs. | Security Policy |
| `CON-003` | Legacy System | Downstream legacy system supports scheduled batch file exchange only (no real-time API). | Legacy System Spec |

---

## 9. Data Lifecycle, Migration & Operations

- **Retention & Deletion Policy**: [Statutory retention start date, duration, post-expiry physical deletion/anonymization window]
- **Initial Migration & Rollout**: [In-scope master data, historical data exclusion, pilot rollout & rollback criteria]
- **Support & Incident Operations**: [Tier-1 support owners, escalation SLA, maintenance window]

---

## 10. Risks & Open Questions (`OQ-xxx`)

> **Rule**: Every `TBD` in this document MUST be listed below with an Owner and Due Date. Zero implementation-blocking `TBD`s may remain `Open` at Stage 9 Readiness sign-off.

| ID | Target Section / Req | Open Question or Risk | Impact | Owner | Due Date | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `OQ-001` | `FR-001` | [Unresolved specification] | Blocker | [Name / Role] | `YYYY-MM-DD` | Open |

---

## 11. Traceability Matrix & Verification Plan

| Business Req (`BR`/`CM`) | User Story (`US`) | Functional / Non-Functional (`FR`/`NFR`) | Acceptance Criteria (`AC`) | Verification Method |
| :--- | :--- | :--- | :--- | :--- |
| `BR-001` | `US-001` | `FR-001`, `NFR-001` | `AC-001-1`, `AC-001-2` | Automated Integration Test / Load Test |
