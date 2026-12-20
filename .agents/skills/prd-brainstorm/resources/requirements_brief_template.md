# Requirements Brief: [Project / Product Name]

> **Document Status**: Draft / Approved
> **Owner**: [Name & Role]
> **Last Updated**: YYYY-MM-DD
> **Target Next Step**: `prd-draft` (begin only after explicit approval)

---

## 1. Background & Problem Statement

### 1.1 Current Workflow (As-Is) & Pain Points
- **Who**: [Affected users, departments, or operational roles]
- **When / Where**: [Frequency, workflow trigger, or business cycle]
- **What Happens Today**: [Concrete bottlenecks, manual effort, or defect modes]
- **Quantified Baseline Cost**: [e.g., 140 support hours/month on manual routing, 32% ticket reassignment rate, 6 SLA breaches/quarter]

### 1.2 Root Cause
- [Underlying structural cause rather than surface symptoms]

### 1.3 Cost of Inaction
- [Quantified business loss, compliance exposure, or operational risk over 6–12 months if unaddressed]

### 1.4 Why Process Changes or Existing Tools Alone Are Insufficient
- [Summary of non-engineering options evaluated and why software investment is justified]

---

## 2. Target Personas & Stakeholders

| Role / Persona | Category (Primary / Approver / Operator / Sponsor) | Primary Goals & Success Criteria | Estimated Headcount & Frequency |
| :--- | :--- | :--- | :--- |
| [e.g., Customer Support Agent] | Primary User | Triage and respond to incoming tickets without manual lookups | 120 users / daily |
| [e.g., Support Team Lead] | Approver | Approve escalations quickly with clear policy visibility | 15 users / daily |
| [e.g., Operations Analyst] | Operator | Track SLA compliance and export weekly audit reports | 3 users / weekly |

---

## 3. Business Goals & Measurable KPIs

| Goal ID | Business Goal | Metric (KPI) | Baseline | Target | Measurement Method & Evaluation Window |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `BG-01` | [e.g., Reduce manual ticket routing effort] | Monthly manual triage hours | 140 hrs / mo | <= 35 hrs / mo | Support ops logs / 3 months post-launch |
| `BG-02` | [e.g., Cut misrouted ticket rework] | Ticket reassignment rate | 32% | <= 8% | Ticketing system logs / 2 months post-launch |

---

## 4. Scope Boundaries

> *Note: Define problem areas and workflow boundaries here—do not list UI designs, APIs, or implementation details yet.*

### 4.1 In-Scope Problem Themes
- **MVP (Phase 1) Must-Solve Themes**:
  - [Theme 1]
  - [Theme 2]
- **Phase 2+ Expansion Themes (Deferred)**:
  - [Theme 3]

### 4.2 Explicit Non-Goals (Out of Scope)
- [Non-Goal 1] — Rationale: [Why excluded]
- [Non-Goal 2] — Rationale: [Why excluded]

---

## 5. Constraints & Assumptions

> *Note: Keep these constraints synchronized with `goldfish_context.md` for Stage 7 Critical Review.*

- **Budget Cap**: [Development cap, initial vendor/cloud cost, monthly operating cost cap]
- **Schedule & Hard Milestones**: [Target launch date, immovable legal/contractual/fiscal deadlines]
- **Team Capacity & Skills**: [Available engineers, skill profile, PM/ops allocation]
- **Security, Privacy & Compliance**: [PII handling, data residency, statutory retention, audit standards]
- **Legacy Systems & Operational Limits**: [Mandatory integrations, protocol constraints, maintenance windows]
- **Key Assumptions**: [Conditions assumed to hold true]

---

## 6. High-Level Risks & Open Questions

| ID | Type (Risk / TBD) | Description | Impact (High/Med/Low) | Owner | Due Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `OQ-01` | TBD | [Unresolved assumption, threshold, or policy] | High | [Name / Role] | YYYY-MM-DD |
| `RSK-01` | Risk | [Anticipated business, legal, or operational risk] | Med | [Name / Role] | YYYY-MM-DD |

---

## 7. Sign-Off Checklist

Confirm every item is checked `[x]` before proceeding to `prd-draft`:

- [ ] Root problem and quantified As-Is baseline are clearly established
- [ ] Measurable outcome KPIs (with targets and evaluation windows) are defined
- [ ] Explicit Non-Goals (Out of Scope) are agreed upon
- [ ] Budget, timeline, staffing, compliance/security, and legacy system constraints are documented
- [ ] Every `TBD` has an assigned Owner and Due Date
- [ ] Stakeholder (user) has explicitly approved this brief
