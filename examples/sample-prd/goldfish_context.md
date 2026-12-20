# Goldfish Context: ReceiptFlow Ground Truth (Current Ops, Policies & Hard Constraints)

> **Purpose**: This file is ground-truth input **ONLY for `prd-review` Stage 7 (Critical Review) and Stage 8 (Zoom-Out Review)**.
> **IMPORTANT**: **NEVER pass this file to Stage 6 (Comprehension Test)**—doing so breaks strict zero-context isolation.

---

## 1. Company & Current Operations (As-Is)

- **Fictional Company**: Sample Corp, a mid-sized B2B company (~450 domestic employees; no overseas offices; international business travel totals ~15 trips/year in EUR/GBP only).
- **Current Expense Workflow**:
  1. Employees attach paper receipts to Excel expense forms and email them to their manager.
  2. Managers review and sign off, forwarding approved sheets to Finance by **17:00 UTC two business days before month-end (internally called `T-2`)**.
  3. Finance specialists (4 staff) manually reconcile receipts against forms and create journal CSV files for the accounting ERP (`CoreLedger`).
- **Observed Pain Facts**:
  - Monthly reconciliation and manual journal entry take **80 hours/month**.
  - Claim rejection rate is **28%**, driven by four primary errors: wrong date, missing receipt, wrong GL account code, and missing attendee names/count on client entertainment expenses.
  - Executive monthly spend reporting is already satisfied by Finance uploading a monthly CSV into existing BI (Looker Studio / spreadsheets); leadership has expressed no demand for real-time dashboards.

---

## 2. Internal Controls & Finance Policy (Non-Negotiable)

- **Approval Policy (Signed Off by External Auditors)**:
  - **Every expense >= \$100 MUST receive explicit manager approval without exception.**
  - **Auto-approval is permitted ONLY for pre-registered local transit commutes under \$50** (auto-approving claims up to \$500 violates internal audit controls).
  - **Self-approval is strictly prohibited for ALL roles, including executives.**
  - Any single claim **>= \$3,000** or client entertainment exceeding **\$100 per attendee** requires **two-stage approval**: Department Head approval PLUS Finance Director secondary approval.
- **Reimbursement Method**:
  - Reimbursements are paid exclusively in **USD via domestic bank transfer (ACH)** twice monthly (15th and month-end).
  - **Cryptocurrency / stablecoin payouts to employees are strictly prohibited** by Corporate Treasury and Tax Policy.

---

## 3. Security, Privacy & AI Governance Policy (Mandatory)

- **Data Residency**: All employee PII, receipt images, and accounting evidence MUST be stored exclusively in **domestic cloud regions (US-only)**.
- **External AI / LLM Governance**:
  - Sending raw data containing PII (names, addresses, phone numbers, credit card numbers, bank details) to **any public external LLM API that retains inputs or trains models on customer data is strictly prohibited**.
  - Any external OCR/AI vendor MUST satisfy all three criteria: (1) signed Zero Data Retention (ZDR) / training opt-out contract, (2) domestic region processing or pre-transmission PII masking, and (3) formal InfoSec vendor review approval.
- **Statutory Tax Retention & Privacy Deletion**:
  - Receipt images, tamper-evident timestamps, and approval/access audit logs MUST be retained in **immutable (WORM) storage for 7 years** (up to **10 years** for loss-carryforward fiscal years). Indefinite storage and ad-hoc deletion are both non-compliant.
  - Personal data MUST be physically deleted or anonymized within **90 days** after the statutory retention period expires.
- **Authentication & Encryption**:
  - Enterprise IdP (**Okta / OIDC SSO**) is mandatory; custom local password login is prohibited.
  - Enforce **TLS 1.3** in transit, **AES-256** at rest, and tamper-evident storage for both **access logs and approval audit logs**.

---

## 4. Legacy System Constraints (`CoreLedger` & Card Issuer)

- **Accounting ERP (`CoreLedger` v4.2, On-Premises)**:
  - **No real-time REST API exists**, and API development is prohibited under the current vendor support contract.
  - External journal ingestion supports **ONLY nightly SFTP CSV batch import at 02:00 UTC (UTF-8 with BOM, fixed 18-column format)**.
  - Scheduled maintenance runs every **Sunday 00:00–04:00 UTC** (SFTP unavailable).
  - Submitting a duplicate voucher ID (idempotency key) triggers error code **`E_DUP_SLIP`**, which **rolls back the entire nightly journal batch**.
- **Corporate Credit Card (SampleCard)**:
  - No real-time API or webhook exists today. Finance downloads a prior-month CSV statement from the issuer portal on the 5th of each month (API is not scheduled until next year).

---

## 5. Budget, Staffing & Hard Deadline (Hard Limits)

- **MVP Budget Cap**: **\$80,000 total** (including cloud and initial OCR setup; ongoing operating cost MUST stay **<= \$2,000/month**).
- **Available Engineering Team**:
  - **2 internal full-stack web engineers** (TypeScript / Python; **0 iOS/Android native mobile engineers**).
  - 1 PM (50% allocation), 1 Finance SME (20% allocation).
- **Hard Launch Deadline**:
  - MVP MUST go live in **3 months** (start of the next fiscal year). The legacy Excel outsourcing contract expires on that date and cannot be extended.
