# prd-agent-plugin

**Elephant-Goldfish Model (EGM) for PRD & Requirements Engineering — Agent Skills & Claude Code Plugin**

[English](./README.md) | 日本語

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Standard](https://img.shields.io/badge/Requirements-ISO%2FIEC%2FIEEE_29148%3A2018-teal.svg)](./.agents/skills/prd-review/references/iso29148_checklist.md)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Progressive_Disclosure-purple.svg)](#スキル構成と段階的開示-progressive-disclosure)

---

## 概要

`prd-agent-plugin` は、**Elephant-Goldfish Model（EGM: 象と金魚モデル）** のアーキテクチャを **PRD（プロダクト要件定義書）・要件定義プロセス** に応用した、オープンソースの Agent Skills ＆ Claude Code Plugin サンプルリポジトリです。

従来の AI 支援による要件定義では、「同じチャットセッション内で PRD を書き、そのまま自己レビューさせる」ため、**起草時の会話記憶・暗黙の前提・確証バイアス（象の盲点）** が残り、曖昧語や致命的な仕様漏れを見落とす問題がありました。

本プラグインは、以下の 2 つの役割を **物理的に分離されたコンテキスト** として設計することで、**ISO/IEC/IEEE 29148:2018** に準拠した検証可能な PRD を効率よく仕上げます。

- **Elephant（象：ステートフルな構想・起草・改訂役）**:
  - ユーザーと対話を重ね、課題背景・制約・ビジネス文脈を深く理解して `requirements_brief.md` と `prd_draft.md` を育てる。
- **Goldfish（金魚：ステートレスな独立監査サブエージェント）**:
  - 親セッションの会話履歴を **一切持たない独立コンテキスト** で 5 段階（Stage 5〜9）の専門監査を実行し、曖昧さ・前提矛盾・例外抜け・YAGNI・テスト不能性を容赦なく摘出する。

---

## 全体ワークフローとコンテキスト隔離アーキテクチャ

```mermaid
flowchart LR
    subgraph Elephant["Elephant（ステートフル：ユーザーと対話）"]
        B["1. prd-brainstorm<br/>課題整理・Non-Goals 合意<br/>(No-Feature-Jump)"]
        D["2. prd-draft<br/>セクション承認ゲート付き<br/>PRD 起草 (ISO 29148:2018)"]
        RSL["4. prd-resolve<br/>4区分トリアージ ＆<br/>反論制限 5 ルール"]
    end

    subgraph Goldfish["3. prd-review（独立サブエージェント × 5体）"]
        S5["Stage 5: 戦略レビュー<br/>課題適合・YAGNI排除"]
        S6["Stage 6: 理解度テスト<br/>完全ゼロ文脈・曖昧語検出"]
        S7["Stage 7: 批判的レビュー<br/>前提資料突合・矛盾・例外系"]
        S8["Stage 8: 引き戻しレビュー<br/>MVP/Phase2/運用回避/削除"]
        S9["Stage 9: 準備テスト<br/>受入基準検証性・境界確定"]
    end

    B -->|"requirements_brief.md<br/>(人間承認)"| D
    D -->|"prd_draft.md"| S5
    D -->|"prd_draft.md のみ"| S6
    D -->|"prd_draft.md +<br/>goldfish_context.md"| S7
    D -->|"prd_draft.md<br/>(+ goldfish_context.md)"| S8
    D -->|"prd_draft.md"| S9
    S5 & S6 & S7 & S8 & S9 -->|"prd_review_report.md"| RSL
    RSL -->|"人間承認後に改訂<br/>prd_resolution_log.md"| Gate{"Blocker / Major<br/>修正あり?"}
    Gate -->|"Yes（再監査: S6/S7/S9）"| Goldfish
    Gate -->|"No（Go）"| Done["PRD 承認・設計着手"]
```

### コンテキスト隔離マトリクス（最重要設計）

| Stage | Goldfish 役割 | 渡してよい入力 | 厳禁入力 |
| :--- | :--- | :--- | :--- |
| **Stage 5** | 戦略レビュー | `prd_draft.md`, (`requirements_brief.md`) | 会話履歴、作成者の言い訳 |
| **Stage 6** | 理解度テスト | **`prd_draft.md` のみ（完全ゼロ文脈）** | **`goldfish_context.md`**、`requirements_brief.md`、会話履歴 |
| **Stage 7** | 批判的レビュー | `prd_draft.md`, **`goldfish_context.md`** | 会話履歴、作成者の意図補足 |
| **Stage 8** | 引き戻しレビュー | `prd_draft.md`, (`goldfish_context.md`) | 会話履歴 |
| **Stage 9** | 準備テスト | `prd_draft.md` | 会話履歴、口頭前提 |

### ISO/IEC/IEEE 29148:2018 との対応（個別要件 9 特性 ＆ 要件集合 5 特性）

Goldfish の 5 段階レビューは、国際規格 **ISO/IEC/IEEE 29148:2018** が定める **個別要件の 9 特性（Clause 5.2.5）** および **要件集合の 5 特性（Clause 5.2.6）** を漏れなく分担検証する設計です（詳細チェックリスト: [`iso29148_checklist.md`](./.agents/skills/prd-review/references/iso29148_checklist.md)）。

| レビュー Stage | 担当する個別要件の 9 特性（Clause 5.2.5） | 担当する要件集合の 5 特性（Clause 5.2.6） | 主な監査焦点 |
| :--- | :--- | :--- | :--- |
| **Stage 5: 戦略レビュー** | **1. Necessary（必要性）**, **2. Appropriate（適切性）** | Able to be validated（妥当性確認可能性） | 課題適合性、定量 KPI、YAGNI 排除、不要な実装手段の混入防止 |
| **Stage 6: 理解度テスト** | **3. Unambiguous（明確性）**, **4. Complete（完全性）**, **5. Singular（単一性）**, **9. Conforming（適合性）** | Comprehensible（理解容易性） | 完全ゼロ文脈での一意理解、禁止曖昧語・未定義社内語の全数検出、複合要件の分離、書式/ID 準拠 |
| **Stage 7: 批判的レビュー** | **6. Feasible（実現可能性）**, **8. Correct（正確性）** | Complete（集合の完全性）, Consistent（一貫性）, Feasible（集合の実現可能性） | 前提資料（`goldfish_context.md`）との矛盾、例外系・競合状態・セキュリティ/法令違反の摘出 |
| **Stage 8: 引き戻しレビュー** | **1. Necessary（必要性）**, **2. Appropriate（適切性）**, **6. Feasible（実現可能性）** | Feasible（集合の実現可能性） | 予算・体制・納期内に収める 4 バケット刈り込み（`MVP` / `Phase 2` / `運用回避` / `削除`） |
| **Stage 9: 準備テスト** | **4. Complete（完全性）**, **5. Singular（単一性）**, **7. Verifiable（検証可能性）**, **9. Conforming（適合性）** | Complete（集合の完全性）, Able to be validated（妥当性確認可能性） | テスト可能な受入基準（Given-When-Then）、境界値・I/F 契約の確定、Owner なし `TBD` ゼロの `Go`/`No-Go` 判定 |

> **個別 9 特性の網羅マッピング**: `1. Necessary`（S5, S8） · `2. Appropriate`（S5, S8） · `3. Unambiguous`（S6） · `4. Complete`（S6, S9） · `5. Singular`（S6, S9） · `6. Feasible`（S7, S8） · `7. Verifiable`（S9） · `8. Correct`（S7） · `9. Conforming`（S6, S9）
>
> **集合 5 特性の網羅マッピング**: `1. Complete`（S7, S9） · `2. Consistent`（S7） · `3. Feasible`（S7, S8） · `4. Comprehensible`（S6） · `5. Able to be validated`（S5, S9）

---

## 4 スキル・パイプライン

| スキル | 役割 | コアガードレール | 出力成果物 |
| :--- | :--- | :--- | :--- |
| **`prd-brainstorm`** | Elephant | **No-Feature-Jump ルール**: 機能や UI の議論に入る前に、根本課題・定量 KPI・制約・Non-Goals を合意する。 | `requirements_brief.md` |
| **`prd-draft`** | Elephant | **セクション単位の人間承認ゲート**: ISO/IEC/IEEE 29148:2018 準拠の ID 体系・トレーサビリティ・Mermaid C4 図を 5 ブロック単位で起草する。 | `prd_draft.md` |
| **`prd-review`** | 5 体の独立 Goldfish | **Fail-Closed サブエージェント必須 ＆ コンテキスト隔離**: 5 体の新規独立サブエージェントを起動。起動不可環境では疑似レビューせず停止通知する。 | `prd_review_report.md` |
| **`prd-resolve`** | Elephant | **4 区分トリアージ ＆ 反論制限 5 ルール**: 全指摘を `PROPOSE FIX` / `CONTEST` / `ESCALATE` / `DECLINE` へ分類し、根拠引用必須・曖昧語反論禁止・反論率 20% 警戒アラート・人間最終決定権を強制する。 | 改訂版 `prd_draft.md` + `prd_resolution_log.md` |

---

## スキル構成と段階的開示 (Progressive Disclosure)

各スキルの `SKILL.md` 本体は実行手順の骨組み（80〜100 行程度）に抑え、YAML フロントマター（`name`, `description`）で必要な時だけロードされる設計です。詳細な監査プロンプトやチェックリストは `references/`、ひな形は `resources/` へ分離しています。

```text
prd-agent-plugin/
├── README.md                          # ドキュメント（英語版・デフォルト）
├── README.ja.md                       # 本ドキュメント（日本語版）
├── LICENSE                            # Apache License 2.0（公式原文）
├── .gitignore                         # OS/エディタ一時ファイルおよびローカル生成レポートを除外
├── .claude-plugin/
│   ├── plugin.json                    # Claude Code プラグインマニフェスト（.agents/skills/ を参照）
│   └── marketplace.json               # Claude Code マーケットプレイス配布用マニフェスト
├── .agents/
│   └── skills/
│       ├── prd-brainstorm/
│       │   ├── SKILL.md               # 課題整理・スコープ合意（No-Feature-Jump ルール）
│       │   └── resources/
│       │       └── requirements_brief_template.md
│       ├── prd-draft/
│       │   ├── SKILL.md               # セクションごとの人間承認を挟む PRD 起草
│       │   └── resources/
│       │       └── prd_template.md    # ISO/IEC/IEEE 29148:2018 準拠の章立て・ID体系
│       ├── prd-review/
│       │   ├── SKILL.md               # Goldfish 5段階レビューのオーケストレーション
│       │   └── references/
│       │       ├── stage5_strategic.md
│       │       ├── stage6_comprehension.md
│       │       ├── stage7_critic.md
│       │       ├── stage8_zoom_out.md
│       │       ├── stage9_readiness.md
│       │       └── iso29148_checklist.md
│       └── prd-resolve/
│           ├── SKILL.md               # 4区分トリアージと反論制限5ルール
│           └── references/
│               └── triage_rules.md
└── examples/
    └── sample-prd/
        ├── prd_draft.md               # 曖昧語・TBD・例外抜け・矛盾を含む架空サンプル PRD
        └── goldfish_context.md        # 現行業務・セキュリティ基準・ERP/予算制約サンプル
```

---

## インストール・使い方

### 1. Antigravity で使う（Agent Skills 標準）

本リポジトリをそのままクローンしてワークスペースとして開くだけで、`.agents/skills/` 配下の 4 スキルが自動検出されます。既存プロジェクトへ組み込む場合は `.agents/skills/` をコピーしてください。

```bash
git clone https://github.com/irihit/prd-agent-plugin.git
cd prd-agent-plugin
# 既存プロジェクトへ導入する場合:
# mkdir -p /path/to/your-project/.agents/skills && cp -r .agents/skills/prd-* /path/to/your-project/.agents/skills/
```

### 2. Claude Code で Plugin として使う

本リポジトリは `.claude-plugin/plugin.json` と `.claude-plugin/marketplace.json` を備えており、重複ファイルなしで `.agents/skills/` を Claude Code Plugin として配布・利用できます。

- **ローカル検証（テスト実行）**（クローンしたリポジトリルート内で実行）:
  ```bash
  claude plugin validate .
  claude --plugin-dir .
  ```
- **マーケットプレイス経由でインストール**:
  ```text
  /plugin marketplace add irihit/prd-agent-plugin
  /plugin install prd-agent-plugin@prd-agent-plugin-marketplace
  ```
  インストール後は `/prd-agent-plugin:prd-brainstorm`, `/prd-agent-plugin:prd-draft`, `/prd-agent-plugin:prd-review`, `/prd-agent-plugin:prd-resolve` として呼び出せます。

---

## クイックスタート（サンプル PRD で今すぐ試す）

`examples/sample-prd/` には、架空の経費精算システム **ReceiptFlow** のドラフト PRD と前提資料を同梱しており、クローン直後にそのまま試用できます。

- [`examples/sample-prd/prd_draft.md`](./examples/sample-prd/prd_draft.md) — 曖昧語・未定義の社内用語・Owner なし `TBD`・例外抜け・YAGNI 機能・規定矛盾を意図的に含めたサンプル PRD
- [`examples/sample-prd/goldfish_context.md`](./examples/sample-prd/goldfish_context.md) — 現実制約（内部統制規定・AI/PII セキュリティ規定・夜間バッチ専用 ERP・3 ヶ月 / 2 名 / \$80,000 上限）

### 今すぐ試す

1. **5 段階 Goldfish レビューを実行する**:
   > `examples/sample-prd/prd_draft.md` を `examples/sample-prd/goldfish_context.md` と合わせて `prd-review` スキルで 5 段階レビューしてください。
   - **Stage 5**: YAGNI 機能（AI 支出パーソナリティ診断、Web3 暗号資産精算）や測定不能 KPI を摘出
   - **Stage 6**: 完全ゼロ文脈で `E-Sync` / `T-2` / `Dept-M` / `Special-Track` / `FinMaster-V2` や `appropriately` / `flexibly` / `fast` / `standard security` 等を全数摘出
   - **Stage 7**: 前提資料との 4 大矛盾（\$500 自動承認 vs \$100 承認必須、外部 LLM 生データ送信 vs AI ガバナンス禁止、リアルタイム API vs 夜間 SFTP CSV 専用 ERP、6 ヶ月 5 名体制 vs 3 ヶ月 2 名 \$80,000 上限）と例外抜けを摘出
   - **Stage 8**: 全機能を `MVP / Phase 2 / 運用回避 / 削除` の 4 バケットへ刈り込み
   - **Stage 9**: Owner/期限なし `TBD` やテスト不能な受入基準を指摘し `No-Go` 判定を出力

2. **4 区分トリアージで人間合意の改訂を行う**:
   > 生成された `examples/sample-prd/prd_review_report.md` をもとに `prd-resolve` スキルを実行してください。
   - 全指摘が `PROPOSE FIX` / `CONTEST` / `ESCALATE` / `DECLINE` に仕分けされ、反論制限 5 ルールによるバイアスチェック付きで人間の承認・意思決定を求めます。
   - *ヒント*: `prd-resolve` を適用すると `examples/sample-prd/prd_draft.md` が直接更新されます。試用後に元へ戻したい場合は `git checkout -- examples/sample-prd/prd_draft.md` を実行するか、別ディレクトリへコピーしてからお試しください。

3. **ゼロから新規 PRD を作る場合**:
   - Step 1: `prd-brainstorm` で課題・KPI・Non-Goals を合意（`requirements_brief.md`）
   - Step 2: `prd-draft` でセクション承認ゲートを挟みながら起草（`prd_draft.md`）
   - Step 3: `goldfish_context.md` を用意して `prd-review` を実行
   - Step 4: `prd-resolve` で改訂し、重要修正があれば再レビュー（Stage 6 / 7 / 9）

---

## 注意点・ガードレール

1. **独立サブエージェント必須（Fail-Closed ルール）**:
   - `prd-review` は、親セッションの会話履歴を遮断した **独立コンテキストのサブエージェント**（Antigravity の `invoke_subagent`、Claude Code の `Agent` / `Task` 等）が起動できない環境では、**同一セッションでの疑似レビューを行わず処理を停止してユーザーへ通知**します。
   - サブエージェント非対応環境で試したい場合は、新規チャットセッションを 5 つ開き、`.agents/skills/prd-review/references/stage5_strategic.md` 〜 `stage9_readiness.md` を手動で投入してください。
2. **反論制限 5 ルール（象の確証バイアス防止）**:
   - `prd-resolve` では、「会話で話したから」「常識だから」という反論や、曖昧語指摘への反論を禁止し、`(Blocker/Major CONTEST + Blocker/Major DECLINE) / Total (Blocker + Major)` が **20% を超えると警告アラート** を発報します。
3. **Human-in-the-Loop（人間の最終決定権）**:
   - ブレスト承認、セクション起草承認、トリアージ承認のすべてで AI 単独の確定を禁止しています。
4. **組織固有情報なし**:
   - テンプレート・チェックリスト・サンプルはすべて汎用構成であり、公開リポジトリとしても社内カスタマイズベースとしても安全に利用できます。

---

## 参考文献・謝辞 (References & Acknowledgments)

- 本リポジトリの設計は、**Elephant-Goldfish Model (EGM)**（[`google/elephant-goldfish-model`](https://github.com/google/elephant-goldfish-model), Apache License 2.0）および [Dave Rensin 氏による原典エッセイ](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) のコンセプトに着想を得て、PRD・要件定義プロセス向けに独立して新規構築したコミュニティサンプルです。
- 本リポジトリは Google の公式プロダクトではなく、Google との提携・推奨関係はありません。

---

## ライセンス

Copyright 2026 irihit. [Apache License, Version 2.0](./LICENSE) の下で公開されています。
