# Awesome Tech Leadership

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Links](https://github.com/tboydar/awesome-tech-leadership/actions/workflows/weekly-link-check.yml/badge.svg)](https://github.com/tboydar/awesome-tech-leadership/actions/workflows/weekly-link-check.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Language](https://img.shields.io/badge/docs-EN%20%7C%20繁體中文-blue)](README.zh-TW.md)

> **A curated, bilingual (English / 繁體中文) knowledge base for tech leaders** —
> engineering methodologies (TDD, BDD, SDD, Clean Architecture…), AI agent
> skills, MCP servers, prompts, loops, evals, and governance. Every entry has a
> verifiable source and a freshness date.

**繁體中文版 README 👉 [README.zh-TW.md](README.zh-TW.md)**

---

## What is this? / 這是什麼？

Tech leaders today juggle two stacks at once: **decades of engineering
methodology** (how to build software well) and a **fast-moving AI tooling
ecosystem** (how to build with agents safely). This repo maps both, side by
side, so you can find the right methodology, skill, MCP server, prompt pattern,
loop, or eval — for you and for every role on your team.

現今的 tech leader 必須同時掌握兩大堆疊：**數十年的軟體工程方法論**（如何把軟體做好）
與**快速演進的 AI 工具生態**（如何安全地與 agent 共建）。本 repo 並列兩者，
幫助你與團隊中的每個角色，快速找到合適的方法論、skill、MCP server、
prompt 模式、loop、eval 資源。

## Who is this for? / 為誰而做？

| Role / 角色 | What you'll find / 你能找到什麼 |
|---|---|
| **PM** / Product | Spec-driven workflows, PRD/story AI assists, roadmap tooling |
| **QA** / QE | AI test generation, contract & mutation testing, flaky-test governance |
| **DEV / RD** | Coding-agent landscape, refactoring & review tooling, codebase navigation |
| **SRE / DevOps** | Incident AI, observability, chaos engineering, DORA measurement |
| **Platform Eng** | IDP & golden paths, GitOps, IaC with AI assists |
| **ERP** | SAP/Odoo/Dynamics/NetSuite AI assists, legacy-modernization patterns |
| **Data / ML** | Data pipelines, data quality, feature stores, MLOps/LLMOps |
| **EM / Tech Lead / CTO** | AI adoption strategy, team topology, compliance (EU AI Act, NIST) |

## Highlights / 功能亮點

- **Two leadership maps in one place / 雙軌知識地圖** — classic engineering methodology and the current AI-agent ecosystem are cross-referenced instead of isolated.
- **Structured entries / 條目結構化** — every entry carries bilingual one-liners, role metadata, license, source URLs, and a `last_verified` date.
- **Machine-readable catalog / 機器可讀索引** — `catalog/index.json` is generated from the docs for search, tooling, and downstream automation.
- **Freshness is enforced / 保鮮自動化** — CI checks metadata, catalog sync, Mermaid rendering, and links; stale entries are surfaced for review.
- **Role-first navigation / 角色導向** — PM, QA, DEV/RD, SRE, Platform, ERP, Data, and EM/CTO sections connect methods to concrete work.

## By the numbers / 數據一覽

| | |
|---|---|
| Curated entries / 策展條目 | **447** across 6 domains / 6 大領域 |
| Unique source URLs / 不重複來源連結 | **703** — incl. 51 arXiv papers and 199 GitHub repositories / 含 51 篇 arXiv 論文、199 個 GitHub repo |
| Role guides / 角色指南 | **8** roles — PM · QA · DEV/RD · SRE · Platform · ERP · Data · EM/CTO |
| AI companies / AI 公司 | **14** — Anthropic · OpenAI · Google · xAI · Mistral · Qwen · z.ai · DeepSeek +6 |
| Mermaid blocks validated / 受驗證 Mermaid 圖 | **16** |
| Entry verification dates / 條目驗證日期 | 2026-11-08 to 2026-11-09; links are also rechecked by weekly CI / 連結另由每週 CI 複驗 |

## Start here / 快速上手

| If you want… / 如果你想… | Go to / 去看 |
|---|---|
| Learn a methodology (TDD, BDD, SDD, DDD, Clean Architecture…) | [docs/01-methodologies.md](docs/01-methodologies.md) |
| Find agent skills & rules (superpowers, pstack, Claude Code skills…) | [docs/02-agent-skills.md](docs/02-agent-skills.md) |
| Find MCP servers, prompt patterns & agent loops | [docs/03-mcp-prompts-loops.md](docs/03-mcp-prompts-loops.md) |
| Read official AI-company engineering insights | [docs/04-ai-companies.md](docs/04-ai-companies.md) |
| Get role-based tool & method recommendations | [docs/05-roles.md](docs/05-roles.md) |
| Set up evals, observability & governance | [docs/06-evals-env-governance.md](docs/06-evals-env-governance.md) |
| Look up shared terminology | [docs/glossary.md](docs/glossary.md) |
| Browse the machine-readable index (JSON) | [catalog/index.json](catalog/index.json) |
| Contribute or fix a dead link | [CONTRIBUTING.md](CONTRIBUTING.md) |

## A decision record for a team lead / 技術決策練習

Pair the [role guide](docs/05-roles.md) with [evaluation and governance](docs/06-evals-env-governance.md). Imagine a team deciding whether to use an assistant for pull request reviews. This sample adapts [Michael Nygard’s architecture decision record](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).

| Field | Example entry |
| --- | --- |
| Context | Reviewers repeatedly flag missing migration notes. The team has ten historical changes with known omissions. |
| Decision | Run the assistant in advisory mode on those changes. Keep merge authority with a person. |
| Status | Proposed. The engineering lead will review the pilot after the tenth change. |
| Consequences | Record missed omissions, incorrect flags and minutes spent verifying suggestions. A faster first response can still increase total review time. |

試跑前請工程師把每個漏項寫成答案表，先封存，再交給助理檢查。若日後更改合併權限，另建決策紀錄並從舊版連過去，讓接手的人看得到當時的取捨。

## Installation & usage / 安裝與使用

For readers, there is nothing to install: open the chapter you need under `docs/`, or query `catalog/index.json` if you are building tooling. 讀者不需要安裝任何東西；直接開啟 `docs/` 內的章節，或用 `catalog/index.json` 建自己的搜尋與工具。

For local maintenance / 本地維護：

```bash
git clone https://github.com/tboydar/awesome-tech-leadership.git
cd awesome-tech-leadership
python3 scripts/test_build_catalog.py
python3 scripts/build_catalog.py --check
python3 scripts/check_mermaid.py
```

The scripts use only the Python 3 standard library. Full Mermaid render validation additionally requires Node.js and `mermaid-cli` (`npm i -g @mermaid-js/mermaid-cli`); run it with `python3 scripts/check_mermaid.py --render`.
腳本只依賴 Python 3 標準函式庫；完整 Mermaid 渲染驗證另需 Node.js 與 `mermaid-cli`（`npm i -g @mermaid-js/mermaid-cli`），再執行 `python3 scripts/check_mermaid.py --render`。

## Project structure / 專案結構

```text
.
├── docs/                  # six curated chapters + glossary / 六篇策展章節與術語表
├── catalog/               # generated index + schema docs / 產生的索引與格式說明
├── scripts/               # catalog builder, tests, Mermaid checks / 索引產生器、測試、Mermaid 檢查
├── .github/               # CI workflows and issue/PR templates / CI 與 issue、PR 範本
├── README.md              # English README / 英文 README
├── README.zh-TW.md        # Traditional Chinese README / 繁體中文 README
├── LICENSE                # MIT license + third-party content note / MIT 授權與第三方內容說明
├── CONTRIBUTING.md        # curation rules and update flow / 策展規則與更新流程
├── feature-plan.md        # roadmap / 路線圖
└── todo.md                # maintainer task list / 維護待辦
```

## FAQ / 常見問題

**Is this a package or an app? / 這是套件或應用程式嗎？**  
No. It is a curated knowledge base plus a generated machine-readable catalog. 不是；本 repo 是策展知識庫，外加自動生成的機器可讀索引。

**Can I reuse the prompt examples? / 可以重用 prompt 範例嗎？**  
Yes. Prompt examples marked as original in `docs/05-roles.md` are safe to adapt into your own team skills; linked third-party content remains governed by its own license. 可以；`docs/05-roles.md` 中標示原創的 prompt 可改寫成團隊自己的 skill，第三方連結內容仍依其原授權。

**Are star counts live? / star 數是即時的嗎？**  
No. Star counts in the entries are snapshots from their verification date, not live metrics. 不是；條目中的 star 數是驗證當日快照，不是即時數據。

**How do I report a dead link? / 如何回報失效連結？**  
Use the broken-link issue template or send a PR with a replacement source and an updated `last_verified` date. 請用 broken-link issue 範本回報，或直接 PR 附上替代來源並更新 `last_verified` 日期。

## Map / 內容地圖

```mermaid
mindmap
  root((Awesome Tech<br/>Leadership))
    Methodologies
      TDD / BDD / ATDD
      SDD spec-driven
      Clean Architecture
      DDD & Event Storming
      DevOps · DORA · SPACE
      Team Topologies
    Agent Skills
      Claude Code Skills
      superpowers
      pstack
      Cursor & Copilot rules
      CLAUDE.md & AGENTS.md
    MCP & Tools
      MCP registry & catalogs
      Dev data obs servers
      MCP clients
      Security caveats
    Prompts & Loops
      CoT ReAct ToT
      Plan act verify loops
      Multi-agent patterns
      Hooks subagents compaction
    AI Company Insights
      Anthropic & OpenAI
      Google & xAI
      Mistral & Qwen
      z.ai & DeepSeek
    Evals & Governance
      LLM & agent evals
      Observability & cost
      EU AI Act & NIST
      OWASP LLM Top 10
```

## Roles at a glance / 角色導覽

```mermaid
flowchart LR
    PM[PM] --> R["docs/05-roles.md → PM section"]
    QA[QA] --> R
    DEV[DEV / RD] --> R
    SRE[SRE / DevOps] --> R
    PLAT[Platform Eng] --> R
    ERP[ERP Eng] --> R
    DATA[Data / ML] --> R
    EM[EM / CTO] --> R
    R --> M["docs/01 Methodologies"]
    R --> S["docs/02 Agent Skills"]
    R --> T["docs/03 MCP · Prompts · Loops"]
    R --> E["docs/06 Evals & Governance"]
    A["docs/04 AI Company Insights"] -.feeds all.-> M
    A -.-> S
    A -.-> T
    A -.-> E
```

## Source & compliance policy / 來源與合規政策

- **Verifiable sources only / 只收可驗證來源** — official docs, official
  engineering blogs, open-source repos, published papers. Every entry carries
  its URL and a `last_verified` date. No invented links, ever.
- **Legal & compliant / 合規合法** — publicly available material only;
  open-source entries record their SPDX license; proprietary products link to
  official product pages only. See [LICENSE](LICENSE) for the third-party
  content note.
- **Bilingual & neutral / 雙語中立** — English terminology with 繁體中文
  one-liners; curated, not advertised.

## Keeping it fresh / 持續更新機制

This repo is built to stay current — freshness is automated, not promised:

```mermaid
flowchart TD
    A[Weekly CI link check] --> B{All links OK?}
    B -- Yes --> C[Auto-close open broken-link issue]
    B -- No --> D[Auto-open broken-link issue<br/>with full report]
    D --> E[Maintainer or contributor<br/>fixes entry / finds replacement]
    E --> F[PR with bumped last_verified date]
    F --> G[Validate: metadata · index sync<br/>· Mermaid render · links]
    G -- pass --> H[Merged ✅]
    G -- fail --> E
    I[Entries older than 90 days] --> J[CI warning list → re-verify]
    J --> F
```

- `python3 scripts/build_catalog.py` — regenerates [catalog/index.json](catalog/index.json) from `docs/*.md`
- `python3 scripts/build_catalog.py --check` — validates entry metadata + index sync
- `python3 scripts/check_mermaid.py --render` — validates every Mermaid diagram renders

## Contributing / 貢獻

New resources, dead-link fixes, and new categories are welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md) for the entry format and update flow /
歡迎新增資源、回報失效連結與提案新分類，格式與流程見
[CONTRIBUTING.md](CONTRIBUTING.md)。

## License / 授權

Code and original content: [MIT](LICENSE). Curated third-party references remain
the property of their respective owners; open-source entries carry their own
SPDX licenses.
程式碼與原創內容採 MIT；收錄之第三方資料版權歸原作者所有，開源條目依其個別授權。
