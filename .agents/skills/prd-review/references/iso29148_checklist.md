# ISO/IEC/IEEE 29148:2018 Requirements Quality Checklist

This checklist operationalizes the **9 Characteristics of Individual Requirements (Clause 5.2.5)** and **5 Characteristics of Sets of Requirements (Clause 5.2.6)** from **ISO/IEC/IEEE 29148:2018** (*Systems and software engineering — Life cycle processes — Requirements engineering*) for objective PRD auditing across Stages 5–9.

---

## 1. Nine Characteristics of Individual Requirements (Clause 5.2.5)

Every requirement statement (`BR-xxx`, `FR-xxx`, `NFR-xxx`, `CON-xxx`) MUST satisfy all 9 characteristics:

| # | Characteristic | Audit Criterion | Typical Anti-Pattern | Primary Stage(s) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Necessary** | Traces to a real business goal, policy, or constraint; removing it would prevent achieving the objective. | Orphan "nice-to-have" feature with no parent `BR-xxx`. | Stage 5, 8 |
| 2 | **Appropriate** | Matches requirements-level abstraction without needlessly dictating implementation choices (unless constrained). | "Store JSONB in PostgreSQL and render via a React modal" (design detail, not a requirement). | Stage 5, 8 |
| 3 | **Unambiguous** | Admits **one and only one** reasonable interpretation by a zero-context reader. | "Handle errors appropriately and display results fast." | Stage 6 |
| 4 | **Complete** | Self-contained without verbal explanation: specifies trigger, actor, conditions, units, and exceptions. | "Send escalation alerts" (missing recipient, channel, trigger, failure behavior). | Stage 6, 9 |
| 5 | **Singular** | Expresses a single capability or constraint per ID; avoids compound clauses and `and/or`. | "Parse inbound orders and auto-ship low-value parcels or alert ops and update warehouse inventory." | Stage 6, 9 |
| 6 | **Feasible** | Achievable within technical, budget, staffing, schedule, and legacy system constraints. | Requiring sub-second streaming sync against a nightly batch-only warehouse system. | Stage 7, 8 |
| 7 | **Verifiable** | Can be objectively proven Pass/Fail via test, measurement, analysis, or inspection. | "Provide a user-friendly and intuitive UI." | Stage 9 |
| 8 | **Correct** | Accurately reflects stakeholder needs, regulations, internal controls, and ground-truth context. | Specifying 14-day refund auto-approval when finance policy caps self-service refunds at 7 days. | Stage 7 |
| 9 | **Conforming** | Adheres to template structure, ID conventions, glossary definitions, and `TBD` governance. | Missing IDs, undefined internal acronyms, unowned/undated `TBD`s. | Stage 6, 9 |

---

## 2. Five Characteristics of Sets of Requirements (Clause 5.2.6)

The PRD as a whole MUST satisfy all 5 set-level characteristics defined in **ISO/IEC/IEEE 29148:2018 Clause 5.2.6**:

| # | Characteristic | Audit Criterion | Typical Anti-Pattern | Primary Stage(s) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Complete** | Covers the full lifecycle: happy paths, exception paths, boundaries, RBAC, NFRs (perf/security/audit/ops), and migration without missing scenarios. | Only happy paths documented; no outage, duplicate, concurrency, or absence handling. | Stage 7, 9 |
| 2 | **Consistent** | Zero contradictions across PRD sections, between diagrams and prose, or against `goldfish_context.md`. | Scope marks a capability Out-of-Scope while an FR lists it as `Must (MVP)`. | Stage 7 |
| 3 | **Feasible** | The combined set is technically, economically (affordable within budget/staffing/schedule), and operationally achievable as a whole. | Bundling 24 person-months of features into a 6 person-month / fixed-budget MVP cap. | Stage 7, 8 |
| 4 | **Comprehensible** | The full set is clearly organized, uses consistent terminology and unique IDs, and is understandable as a whole by a zero-context stakeholder. | Undefined internal codes, inconsistent role names, and duplicated rules scattered across sections. | Stage 6 |
| 5 | **Able to be validated** | The full set clearly reflects bounded stakeholder needs/Non-Goals and can be validated against real business outcomes and acceptance criteria. | Unbounded scope with unmeasurable KPIs and subjective acceptance criteria that cannot prove mission success. | Stage 5, 9 |

---

## 3. Prohibited Ambiguous Terms & Deterministic Rewrites

Any occurrence below without numeric thresholds, algorithms, or closed enumerations violates `Unambiguous` / `Verifiable`:

| Banned Term | Why It Fails | Deterministic Rewrite Example |
| :--- | :--- | :--- |
| `appropriately` | Leaves behavior up to implementer guesswork | "Return HTTP `400` (`ERR_INVALID_FORMAT`) and log the failure event." |
| `fast` / `quickly` | Cannot write a Pass/Fail performance test | "Respond within P95 <= 800 ms and P99 <= 2.0 s at 100 RPS peak load." |
| `flexibly` | Unbounded scope creep | "Allow admins to toggle visibility and order of the 10 CSV export columns." |
| `as needed` | Undefined trigger condition | "Trigger an automated escalation alert whenever queue latency exceeds 15 minutes." |
| `user-friendly` / `intuitive` | Subjective; untestable | "At least 4 of 5 first-time UAT users complete onboarding in <= 4 minutes without documentation." |
| `standard security` | Drops mandatory compliance/audit controls | "Enforce OIDC SSO, least-privilege RBAC, TLS 1.3, AES-256, and OWASP ASVS L2 V2/V3/V4 controls." |
| `etc.` / `and so on` | Open-ended list violates Complete / Unambiguous | "Support strictly three attachment formats: `CSV`, `JSON`, and `PDF` (<= 25 MB each)." |
| Unowned `TBD` | Forgotten until mid-implementation | "`TBD (OQ-003 / Owner: Security Lead / Due: 2026-05-15)`" |
