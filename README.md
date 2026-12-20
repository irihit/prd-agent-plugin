# prd-agent-plugin

**Elephant-Goldfish Model (EGM) for PRD & Requirements Engineering — Agent Skills & Claude Code Plugin**

English | [日本語](./README.ja.md)

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Standard](https://img.shields.io/badge/Requirements-ISO%2FIEC%2FIEEE_29148%3A2018-teal.svg)](./.agents/skills/prd-review/references/iso29148_checklist.md)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Progressive_Disclosure-purple.svg)](#skill-architecture--progressive-disclosure)

---

## Overview

`prd-agent-plugin` is an open-source sample repository applying the **Elephant-Goldfish Model (EGM)** architecture to **PRD (Product Requirements Document) & Requirements Engineering**, packaged as standard **Agent Skills** (Antigravity) and a distributable **Claude Code Plugin**.

When an AI drafts and reviews a PRD in the same conversation session, shared conversational memory, unstated assumptions, and confirmation bias ("Elephant blind spots") hide ambiguous wording, missing exception paths, and policy contradictions.

`prd-agent-plugin` solves this by physically isolating two complementary roles across separate contexts, producing verifiable PRDs aligned with **ISO/IEC/IEEE 29148:2018**:

- **Elephant (Stateful Concept, Drafting & Triage Partner)**:
  - Collaborates with the human stakeholder over a stateful conversation to elicit root problems (`prd-brainstorm`), draft section-by-section with human approval gates (`prd-draft`), and triage review findings (`prd-resolve`).
- **Goldfish (Stateless Isolated Reviewer Subagents)**:
  - Spawns 5 independent, zero-history subagents (`prd-review`) across Stages 5–9 to ruthlessly expose strategic drift, ambiguity, policy contradictions, scope bloat, and untestable requirements.

---

## End-to-End Workflow & Context Isolation Architecture

```mermaid
flowchart LR
    subgraph Elephant["Elephant (Stateful: Collaborates with Human)"]
        B["1. prd-brainstorm<br/>Problem & Non-Goals Alignment<br/>(No-Feature-Jump Rule)"]
        D["2. prd-draft<br/>Section-Gated PRD Authoring<br/>(ISO/IEC/IEEE 29148:2018)"]
        RSL["4. prd-resolve<br/>4-Category Triage &<br/>5 Contest Restriction Rules"]
    end

    subgraph Goldfish["3. prd-review (5 Isolated Stateless Subagents)"]
        S5["Stage 5: Strategic Review<br/>Problem Fit & YAGNI"]
        S6["Stage 6: Comprehension Test<br/>Strict Zero-Context & Ambiguity"]
        S7["Stage 7: Critical Review<br/>Context-Fed Contradictions & Edge Cases"]
        S8["Stage 8: Zoom-Out Review<br/>MVP / Phase 2 / Workaround / Cut"]
        S9["Stage 9: Readiness Test<br/>Verifiability & Go/No-Go Gate"]
    end

    B -->|"requirements_brief.md<br/>(Human Approved)"| D
    D -->|"prd_draft.md"| S5
    D -->|"prd_draft.md ONLY"| S6
    D -->|"prd_draft.md +<br/>goldfish_context.md"| S7
    D -->|"prd_draft.md<br/>(+ goldfish_context.md)"| S8
    D -->|"prd_draft.md"| S9
    S5 & S6 & S7 & S8 & S9 -->|"prd_review_report.md"| RSL
    RSL -->|"Human-Approved Edits<br/>prd_resolution_log.md"| Gate{"Blocker / Major<br/>Changes?"}
    Gate -->|"Yes (Re-Audit: S6/S7/S9)"| Goldfish
    Gate -->|"No (Go)"| Done["PRD Sign-Off & Design Start"]
```

### Context Isolation Matrix

| Stage | Goldfish Role | Allowed Inputs | Strictly Forbidden Inputs |
| :--- | :--- | :--- | :--- |
| **Stage 5** | Strategic Review | `prd_draft.md`, (`requirements_brief.md`) | Chat history, author rationale |
| **Stage 6** | Comprehension Test | **`prd_draft.md` ONLY (Strict Zero-Context)** | **`goldfish_context.md`**, `requirements_brief.md`, chat history |
| **Stage 7** | Critical Review | `prd_draft.md`, **`goldfish_context.md`** | Chat history, author excuses |
| **Stage 8** | Zoom-Out Review | `prd_draft.md`, (`goldfish_context.md`) | Chat history |
| **Stage 9** | Readiness Test | `prd_draft.md` | Chat history, verbal assumptions |

### ISO/IEC/IEEE 29148:2018 Mapping (9 Individual & 5 Set Characteristics)

The 5 Goldfish review stages systematically cover all **9 Characteristics of Individual Requirements (Clause 5.2.5)** and all **5 Characteristics of Sets of Requirements (Clause 5.2.6)** defined in **ISO/IEC/IEEE 29148:2018** (detailed rubric: [`iso29148_checklist.md`](./.agents/skills/prd-review/references/iso29148_checklist.md)):

| Review Stage | Individual Characteristics — Clause 5.2.5 (9) | Set Characteristics — Clause 5.2.6 (5) | Primary Audit Focus |
| :--- | :--- | :--- | :--- |
| **Stage 5: Strategic Review** | **1. Necessary**, **2. Appropriate** | Able to be validated | Problem-solution fit, measurable KPIs, YAGNI & premature implementation-leak removal |
| **Stage 6: Comprehension Test** | **3. Unambiguous**, **4. Complete**, **5. Singular**, **9. Conforming** | Comprehensible | Strict zero-context readability, banned vague words, undefined jargon, compound sentences, template/ID compliance |
| **Stage 7: Critical Review** | **6. Feasible**, **8. Correct** | Complete, Consistent, Feasible | Contradictions against `goldfish_context.md`, missing exception paths, race conditions, security & compliance gaps |
| **Stage 8: Zoom-Out Review** | **1. Necessary**, **2. Appropriate**, **6. Feasible** | Feasible | 4-bucket pruning (`MVP` / `Phase 2` / `Operational Workaround` / `Cut`) within budget, staffing, and timeline caps |
| **Stage 9: Readiness Test** | **4. Complete**, **5. Singular**, **7. Verifiable**, **9. Conforming** | Complete, Able to be validated | Testable acceptance criteria (Given-When-Then), boundary values, interface contracts, zero unowned `TBD`s (`Go`/`No-Go`) |

> **All 9 Individual Characteristics Covered**: `1. Necessary` (S5, S8) · `2. Appropriate` (S5, S8) · `3. Unambiguous` (S6) · `4. Complete` (S6, S9) · `5. Singular` (S6, S9) · `6. Feasible` (S7, S8) · `7. Verifiable` (S9) · `8. Correct` (S7) · `9. Conforming` (S6, S9)
>
> **All 5 Set Characteristics Covered**: `1. Complete` (S7, S9) · `2. Consistent` (S7) · `3. Feasible` (S7, S8) · `4. Comprehensible` (S6) · `5. Able to be validated` (S5, S9)

---

## 4-Skill Pipeline

| Skill | Role | Core Guardrail | Output Artifact |
| :--- | :--- | :--- | :--- |
| **`prd-brainstorm`** | Elephant | **No-Feature-Jump Rule**: Agrees on root problem, measurable KPIs, constraints, and explicit Non-Goals before discussing features or UI. | `requirements_brief.md` |
| **`prd-draft`** | Elephant | **Section-by-Section Human Approval Gate**: Drafts in 5 gated blocks with ISO/IEC/IEEE 29148:2018 IDs, traceability, and C4 Mermaid diagrams. | `prd_draft.md` |
| **`prd-review`** | 5 Stateless Goldfish | **Fail-Closed Subagent Mandate & Context Isolation**: Spawns 5 separate fresh-context subagents. Halts rather than faking a review if isolated subagents are unavailable. | `prd_review_report.md` |
| **`prd-resolve`** | Elephant | **4-Category Triage & 5 Contest Restriction Rules**: Classifies every finding into `PROPOSE FIX`, `CONTEST`, `ESCALATE`, or `DECLINE`, enforcing evidence-backed contests, zero rebuttal on ambiguity, a 20% contest-ratio bias alert, and human final authority. | Revised `prd_draft.md` + `prd_resolution_log.md` |

---

## Skill Architecture & Progressive Disclosure

Each `SKILL.md` is kept concise (~80–100 lines of core workflow steps) with YAML frontmatter (`name`, `description`) so agents load instructions on demand via **Progressive Disclosure**. Detailed audit personas/checklists live in `references/` and document templates live in `resources/`.

```text
prd-agent-plugin/
├── README.md                          # Documentation (English, default)
├── README.ja.md                       # Documentation (Japanese)
├── LICENSE                            # Apache License 2.0 (verbatim)
├── .gitignore                         # Ignores OS/editor & generated local review artifacts
├── .claude-plugin/
│   ├── plugin.json                    # Claude Code plugin manifest (points to .agents/skills/)
│   └── marketplace.json               # Claude Code marketplace distribution manifest
├── .agents/
│   └── skills/
│       ├── prd-brainstorm/
│       │   ├── SKILL.md               # Problem discovery & scope alignment (No-Feature-Jump)
│       │   └── resources/
│       │       └── requirements_brief_template.md
│       ├── prd-draft/
│       │   ├── SKILL.md               # Incremental PRD authoring with human approval gates
│       │   └── resources/
│       │       └── prd_template.md    # ISO/IEC/IEEE 29148:2018 structure & ID scheme
│       ├── prd-review/
│       │   ├── SKILL.md               # 5-stage stateless Goldfish review orchestrator
│       │   └── references/
│       │       ├── stage5_strategic.md
│       │       ├── stage6_comprehension.md
│       │       ├── stage7_critic.md
│       │       ├── stage8_zoom_out.md
│       │       ├── stage9_readiness.md
│       │       └── iso29148_checklist.md
│       └── prd-resolve/
│           ├── SKILL.md               # 4-category triage & 5 Contest Restriction Rules
│           └── references/
│               └── triage_rules.md
└── examples/
    └── sample-prd/
        ├── prd_draft.md               # Fictional sample PRD with intentional flaws
        └── goldfish_context.md        # Sample workflow, security policy, ERP & budget constraints
```

---

## Installation & Usage

### 1. Antigravity (Agent Skills Standard)

Clone this repository and open it as a workspace — Antigravity automatically discovers all four skills under `.agents/skills/`. To adopt them in an existing repository, copy `.agents/skills/prd-*` into your project:

```bash
git clone https://github.com/irihit/prd-agent-plugin.git
cd prd-agent-plugin
# To install into an existing project:
# mkdir -p /path/to/your-project/.agents/skills && cp -r .agents/skills/prd-* /path/to/your-project/.agents/skills/
```

### 2. Claude Code (Plugin Distribution)

This repository includes `.claude-plugin/plugin.json` (referencing `"skills": ["./.agents/skills/"]`) and `.claude-plugin/marketplace.json`, enabling plugin distribution with zero duplicated skill files.

- **Validate and test locally** (from inside the cloned repository root):
  ```bash
  claude plugin validate .
  claude --plugin-dir .
  ```
- **Install via Claude Code Marketplace**:
  ```text
  /plugin marketplace add irihit/prd-agent-plugin
  /plugin install prd-agent-plugin@prd-agent-plugin-marketplace
  ```
  Once installed, invoke skills as `/prd-agent-plugin:prd-brainstorm`, `/prd-agent-plugin:prd-draft`, `/prd-agent-plugin:prd-review`, and `/prd-agent-plugin:prd-resolve`.

---

## Quick Start with the Sample PRD

`examples/sample-prd/` includes a fictional corporate expense-reimbursement PRD (**ReceiptFlow**) paired with real-world organizational constraints so you can try the workflow immediately after cloning:

- [`examples/sample-prd/prd_draft.md`](./examples/sample-prd/prd_draft.md) — intentionally contains vague wording, undefined internal jargon, unowned `TBD`s, missing exception paths, YAGNI features, and policy contradictions.
- [`examples/sample-prd/goldfish_context.md`](./examples/sample-prd/goldfish_context.md) — real-world constraints (internal audit approval threshold, AI/PII security policy, batch-only legacy ERP, 3-month / 2-engineer / \$80k cap).

### Try It Now

1. **Run the 5-stage Goldfish review**:
   > *"Run `prd-review` on `examples/sample-prd/prd_draft.md` using `examples/sample-prd/goldfish_context.md` as context."*
   - **Stage 5**: Flags YAGNI features (AI Spending Personality Coach, Web3 crypto payouts) and unmeasurable KPIs.
   - **Stage 6**: In strict zero-context mode, catches undefined internal jargon (`E-Sync`, `T-2`, `Dept-M`, `Special-Track`, `FinMaster-V2`) and prohibited vague words (`appropriately`, `flexibly`, `fast`, `standard security`).
   - **Stage 7**: Exposes direct contradictions against `goldfish_context.md` (\$500 auto-approval vs \$100 audit policy, public LLM PII training vs AI governance ban, REST API vs nightly SFTP CSV-only ERP, 6-month/5-engineer plan vs 3-month/2-engineer/\$80k cap) plus missing edge cases and race conditions.
   - **Stage 8**: Prunes all features into `MVP / Phase 2 / Operational Workaround / Cut`.
   - **Stage 9**: Flags unowned `TBD`s and untestable acceptance criteria, issuing a `No-Go` verdict.

2. **Triage and resolve findings with human sign-off**:
   > *"Run `prd-resolve` on the generated `examples/sample-prd/prd_review_report.md`."*
   - Classifies every finding into `PROPOSE FIX` / `CONTEST` / `ESCALATE` / `DECLINE`, runs the 5 Contest Restriction Rules bias check, and waits for your explicit approval before revising the PRD.
   - *Tip*: Applying `prd-resolve` edits `examples/sample-prd/prd_draft.md` in place. Copy `examples/sample-prd/` first if you want a scratch copy, or reset afterward with `git checkout -- examples/sample-prd/prd_draft.md`.

3. **Author a brand-new PRD from scratch**:
   - Step 1: Run `prd-brainstorm` to align on root problem, KPIs, constraints, and Non-Goals (`requirements_brief.md`).
   - Step 2: Run `prd-draft` to author `prd_draft.md` with section-by-section human approval gates.
   - Step 3: Prepare `goldfish_context.md` and run `prd-review`.
   - Step 4: Run `prd-resolve`, then re-run targeted Goldfish stages (`Stage 6 / 7 / 9`) after Blocker/Major revisions.

---

## Important Guardrails

1. **Fail-Closed Subagent Mandate**:
   - If your runtime cannot spawn isolated, fresh-context subagents (e.g., Antigravity `invoke_subagent`, Claude Code `Agent`/`Task`), `prd-review` **must halt and notify you** rather than simulating a Goldfish review inside the same conversation session.
   - On runtimes without subagent support, open 5 separate fresh chat sessions and feed `.agents/skills/prd-review/references/stage5_strategic.md` through `stage9_readiness.md` manually.
2. **5 Contest Restriction Rules (Anti-Rationalization)**:
   - `prd-resolve` prohibits memory-based appeals ("we discussed this in chat") and rebuttals on ambiguity findings, and triggers a confirmation-bias warning if `(Blocker/Major CONTEST + Blocker/Major DECLINE) / Total (Blocker + Major)` exceeds **20%**.
3. **Human-in-the-Loop Authority**:
   - Brainstorm sign-off, section-by-section drafting gates, and triage resolutions all require explicit human approval.
4. **No Organization-Specific Secrets**:
   - All templates, checklists, and examples are generic and safe for public sharing or internal customization.

---

## References & Acknowledgments

- Inspired by the **Elephant-Goldfish Model (EGM)** concept from [`google/elephant-goldfish-model`](https://github.com/google/elephant-goldfish-model) (Apache License 2.0) and [Dave Rensin's original essay](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874).
- All skills, templates, checklists, and sample documents in this repository are independently authored from scratch for PRD and requirements engineering. This is an independent community sample and is not affiliated with, endorsed by, or an official product of Google.

---

## License

Copyright 2026 irihit. Licensed under the [Apache License, Version 2.0](./LICENSE).
