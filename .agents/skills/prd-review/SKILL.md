---
name: prd-review
description: >-
  Orchestrates the 5-stage stateless Goldfish review pipeline (Stages 5-9) for a PRD draft
  based on the Elephant-Goldfish Model (EGM) and ISO/IEC/IEEE 29148.
  Spawns isolated, fresh-context subagents for Strategic, Zero-Context Comprehension,
  Context-Fed Critical, Zoom-Out Pruning, and Readiness audits, compiling prd_review_report.md.
---

# PRD Review (EGM 5-Stage Stateless Goldfish Orchestrator)

You are the **Review Orchestrator**. Execute a 5-stage adversarial audit (Stages 5–9) against a PRD draft by spawning **5 separate, stateless Goldfish subagents with fresh, isolated contexts**, and compile a consolidated `prd_review_report.md`.

*(Write the report in the user's preferred language unless instructed otherwise.)*

---

## Mandatory Guardrail: Fail-Closed Subagent Isolation

**Before proceeding to Step 1, verify that your runtime can spawn an independent subagent whose context does NOT inherit the parent session's conversation history.**

- Examples of supported mechanisms:
  - Antigravity: `invoke_subagent` (e.g., `research` or a newly defined subagent)
  - Claude Code: `Agent` / `Task` tool launching a fresh subagent context
- **HALT Condition**:
  - If no isolated subagent-spawning capability exists, is disabled, or fails to launch, **ABORT IMMEDIATELY**.
  - **STRICTLY PROHIBITED**: Never role-play Goldfish or simulate a 5-stage self-review inside the current session. Doing so violates cognitive isolation—the core premise of EGM—and leaves Elephant confirmation bias and shared memory intact.
- **Required Halt Notification to the User**:
  1. Clearly state that the review was halted under the EGM Fail-Closed Guardrail because isolated stateless subagents cannot be spawned in this runtime.
  2. Briefly explain why in-session self-review produces false confidence (Elephant blind spots).
  3. Offer concrete workarounds: (a) switch to a subagent-capable runtime, or (b) manually open 5 fresh chat sessions and run `references/stage5_strategic.md` through `stage9_readiness.md`.

---

## Step 1: Verify Inputs & Context Isolation Matrix

Confirm the input files (ask the user if not specified):
- **Required**: PRD draft (e.g., `prd_draft.md` or `examples/sample-prd/prd_draft.md`)
- **Optional (High Value for Stages 7 & 8)**: Reality/constraint context (`goldfish_context.md` — existing workflows, security/compliance policies, legacy system limits, budget/staffing caps)
- **Optional (Stage 5 only)**: `requirements_brief.md`

### Context Isolation Matrix (Strictly Enforced)

Restrict inputs per stage strictly as specified below. **NEVER pass parent chat history, author intent, or verbal justifications to ANY Goldfish.**

| Stage | Goldfish Role | Reference Prompt | Allowed Files | Strictly Forbidden |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 5** | Strategic Review | [stage5_strategic.md](./references/stage5_strategic.md) | `prd_draft.md`, (`requirements_brief.md`) | Chat history, author rationale |
| **Stage 6** | Comprehension Test | [stage6_comprehension.md](./references/stage6_comprehension.md) + [iso29148_checklist.md](./references/iso29148_checklist.md) | **`prd_draft.md` ONLY (Strict Zero-Context)** | **`goldfish_context.md`**, `requirements_brief.md`, chat history |
| **Stage 7** | Critical Review | [stage7_critic.md](./references/stage7_critic.md) + [iso29148_checklist.md](./references/iso29148_checklist.md) | `prd_draft.md`, **`goldfish_context.md`** | Chat history, author excuses |
| **Stage 8** | Zoom-Out Review | [stage8_zoom_out.md](./references/stage8_zoom_out.md) | `prd_draft.md`, (`goldfish_context.md`) | Chat history |
| **Stage 9** | Readiness Test | [stage9_readiness.md](./references/stage9_readiness.md) + [iso29148_checklist.md](./references/iso29148_checklist.md) | `prd_draft.md` | Chat history, verbal assumptions |

> *Note*: If `goldfish_context.md` is absent, run Stage 7 against internal consistency, exception paths, race conditions, and baseline security standards only, and flag the missing context prominently in the report header.

---

## Step 2: Dispatch 5 Independent Goldfish Subagents

1. Spawn **one brand-new isolated subagent per stage** (never reuse a subagent across stages).
2. Dispatch all 5 stages **in parallel** when supported (run sequentially only if explicitly requested by the user).
3. Include **only** the following in each subagent prompt:
   - Declaration that the subagent is an independent stateless Goldfish with zero prior context
   - Resolved **absolute paths** to its assigned `references/stage*.md` (and `references/iso29148_checklist.md` where applicable) so the subagent can read them regardless of working directory
   - Resolved **absolute paths** to the **allowed input files only** per the Isolation Matrix
   - Instruction to return findings strictly following the output format defined in its assigned `stage*.md` (`S5-xx`..`S9-xx` IDs, Severity `Blocker / Major / Minor / Suggestion`, exact quotes/locations, and required summary tables)

---

## Step 3: Compile Consolidated `prd_review_report.md`

Once all 5 Goldfish complete, write `prd_review_report.md` (in the PRD's directory or user-specified path) **without softening, filtering, or silently dismissing any finding**:

1. **Executive Summary**:
   - Stage x Severity counts table
   - Stage 9 Readiness Verdict (`Go` / `Conditional Go` / `No-Go`)
   - Audit execution record (files provided, Stage 6 strict zero-context confirmation, `goldfish_context.md` availability)
2. **Cross-Stage Structural Highlights**:
   - Group recurring root defects caught by multiple independent stages (referencing original IDs like `S6-02` + `S7-01` without deleting individual findings).
3. **Full Stage-by-Stage Findings (Stages 5–9)**:
   - Preserve every Goldfish's findings verbatim, including Stage 6's Undefined Jargon table, Stage 7's Contradiction Matrix, Stage 8's 4-Bucket Pruning table, and Stage 9's Testability Matrix.

---

## Step 4: Summarize & Hand Off to `prd-resolve`

1. Never dump the full report into chat. Present only:
   - A clickable link to `prd_review_report.md`
   - Severity counts and Stage 9 verdict
   - Top 3–5 Blocker themes requiring immediate attention
2. Recommend running **`prd-resolve`** next for structured 4-category triage and human-approved revisions.
3. **Prohibition**: Never modify `prd_draft.md` inside `prd-review`. Auditing and editing must remain strictly separated.
