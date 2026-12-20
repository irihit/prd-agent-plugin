# Triage Rubric & 5 Contest Restriction Rules

Detailed reference for `prd-resolve` to classify Goldfish findings objectively and prevent Elephant confirmation bias.

---

## 1. 4-Category Triage Decision Tree

Evaluate every finding (`S5-xx`..`S9-xx`) top-to-bottom:

```text
[Incoming Goldfish Finding]
  │
  ├─ Q1. Does it flag vague wording, undefined jargon, unstated assumptions, or an unowned TBD?
  │     └─ YES -> PROPOSE FIX (if resolvable from existing facts/policy) or ESCALATE (if new decision needed).
  │               NEVER CONTEST.
  │
  ├─ Q2. Does it require a business/product/budget/scope trade-off (MVP vs Phase 2, Build vs Buy, new threshold)?
  │     └─ YES -> ESCALATE (present Option A / B / C with trade-offs for human decision).
  │
  ├─ Q3. Can you prove via a verbatim quote from the PRD or goldfish_context.md that Goldfish factually misread it?
  │     └─ YES -> CONTEST (verbatim quote required; if buried/unclear, prefer PROPOSE FIX to add cross-reference).
  │
  ├─ Q4. Is it a clear defect, contradiction, missing exception, or untestable AC fixable within agreed constraints?
  │     └─ YES -> PROPOSE FIX (draft concrete Before/After text).
  │
  └─ Q5. Is it explicitly out-of-scope, moot due to feature deletion, or a low-impact accepted risk?
        └─ YES -> DECLINE (state rationale + accepted risk; require explicit human sign-off).
```

### Category Details

#### 1. `PROPOSE FIX`
- **Examples**:
  - Replacing vague words (*"fast"*, *"appropriately"*) with deterministic thresholds or error codes.
  - Splitting compound requirements (Singular violation) into separate IDs.
  - Defining missing jargon in the Glossary.
  - Fixing direct policy/system contradictions using verified facts from `goldfish_context.md`.
  - Adding missing exception flows, boundary values, optimistic locking, and Given-When-Then ACs.
- **Required Output**: Target location + concrete Before/After revision plan.

#### 2. `CONTEST` (Rare & Strictly Policed)
- **Valid Examples**:
  - Goldfish claims *"approver permissions are missing"*, but Section 2 and `FR-004` explicitly and unambiguously define them.
  - Goldfish misreads a constraint in `goldfish_context.md` (e.g., citing 3-year retention when the file states 7 years).
- **Required Output**: Exact **verbatim quote** (section, ID, line) proving factual error.
- **Note**: If the detail *is* written somewhere obscure and a zero-context reader missed it, prefer `PROPOSE FIX` (improve clarity/cross-reference) over a defensive `CONTEST`.

#### 3. `ESCALATE`
- **Examples**:
  - Stage 8 scope pruning choices (deferring secondary client channels or external partner integrations to Phase 2).
  - Build vs Buy trade-offs (custom minimal MVP vs off-the-shelf SaaS).
  - Resolving budget/timeline collisions or choosing new NFR/KPI targets for open `TBD`s.
- **Required Output**: Issue summary, 2–3 realistic options (Option A / B / C), pros/cons (cost, schedule, risk, KPI impact), and Elephant recommendation.

#### 4. `DECLINE`
- **Examples**:
  - Detailed spec questions for a feature being deleted/deferred (e.g., custom billing webhook rules after deferring external billing to Phase 2).
  - Out-of-scope suggestions explicitly excluded by Non-Goals.
- **Required Output**: Clear rationale, accepted risk, and reversal condition (if linked to an `ESCALATE` decision). Always requires explicit human confirmation.

---

## 2. Five Contest Restriction Rules (Anti-Rationalization Examples)

| # | Rule | Violation (NG) | Compliant Disposition (OK) |
| :--- | :--- | :--- | :--- |
| **1** | **No-Memory-Appeal** | *"We agreed in brainstorm that `Tier-B` means VP escalation, so `CONTEST`."* | Undocumented in the PRD -> Stage 6 is right. Use `PROPOSE FIX` to add it to Glossary & `FR`. |
| **2** | **Evidence-Required** | *"Security is obviously covered by our stack, so `CONTEST`."* | No verbatim evidence -> `CONTEST` forbidden. Use `PROPOSE FIX` to specify TLS 1.3, AES-256, OIDC, RBAC. |
| **3** | **Zero-Rebuttal on Ambiguity** | *"`Fast` is obvious to any web developer, so `CONTEST`."* | Never contest ambiguity findings. Use `PROPOSE FIX` (`P95 <= 800ms`) or `ESCALATE`. |
| **4** | **20% Contest Cap** | Marking 4 of 10 Blocker/Major findings (40%) as `CONTEST`/`DECLINE` silently. | Auto-trigger **`⚠️ Elephant Confirmation Bias Alert`**, re-audit every item, and escalate to user. |
| **5** | **Human Final Authority** | Editing `prd_draft.md` and closing findings without user approval. | Present triage matrix + `ESCALATE` options; edit files only after explicit human sign-off. |

---

## 3. Resolution Log (`prd_resolution_log.md`) Template

Write a complete audit trail after applying approved edits:

```markdown
# PRD Review Resolution Log

- **Target PRD**: `prd_draft.md` (v0.1 -> v0.2)
- **Source Review Report**: `prd_review_report.md`
- **Resolved Date**: `YYYY-MM-DD`
- **Approved By**: [Human Approver / User]

## Summary
- Total Findings: XX
  - `PROPOSE FIX`: X (applied)
  - `ESCALATE`: Y (human decided & applied)
  - `CONTEST`: Z (evidence verified & human approved)
  - `DECLINE`: W (risk accepted & human approved)
- Blocker / Major Contest+Decline Ratio: `((Blocker/Major CONTEST + Blocker/Major DECLINE) / Total (Blocker + Major))` = XX% (20% Cap: PASS / Bias Alert Reviewed)

## Finding-by-Finding Final Dispositions

| Finding ID | Stage | Severity | Final Disposition | Decision / Rationale / Verbatim Evidence | Updated PRD Section |
| :--- | :---: | :---: | :--- | :--- | :--- |
| `S5-01` | Stage 5 | Blocker | `ESCALATE` -> Option A | Removed YAGNI feature | Sections 3, 6 |
| `S6-01` | Stage 6 | Blocker | `PROPOSE FIX` | Replaced `"fast"` with `P95 <= 800ms` | `NFR-001` |
| `S7-01` | Stage 7 | Blocker | `PROPOSE FIX` | Aligned self-service refund window from 14 days to 7-day finance policy | `FR-003` |

## Recommended Re-Review
- Run fresh stateless Goldfish stages: Stage 6 (Comprehension), Stage 7 (Critical), Stage 9 (Readiness).
```
