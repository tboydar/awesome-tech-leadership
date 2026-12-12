# Awesome Tech Leadership — 繁體中文版

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Links](https://github.com/tboydar/awesome-tech-leadership/actions/workflows/weekly-link-check.yml/badge.svg)](https://github.com/tboydar/awesome-tech-leadership/actions/workflows/weekly-link-check.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Language](https://img.shields.io/badge/docs-EN%20%7C%20繁體中文-blue)](README.md)

> **給 tech leader 的雙語（English / 繁體中文）知識庫** —
> 軟體工程方法論（TDD、BDD、SDD、Clean Architecture⋯）、AI agent skills、
> MCP servers、prompts、loops、evals 與治理。每則條目都有可驗證的來源與保鮮日期。

**English README 👉 [README.md](README.md)**

---

## 這是什麼？

現今的 tech leader 必須同時掌握兩大堆疊：**數十年的軟體工程方法論**（如何把軟體做好）
與**快速演進的 AI 工具生態**（如何安全地與 agent 共建）。本 repo 並列兩者，
幫助你與團隊中的每個角色——PM、QA、DEV、RD、SRE、Platform engineer、ERP 工程師、Data/ML engineer、EM/CTO——
快速找到合適的方法論、skill、MCP server、prompt 模式、loop 與 eval 資源。

## 為誰而做？

| 角色 | 你能找到什麼 |
|---|---|
| **PM** / 產品 | Spec-driven 流程、PRD／user story AI 輔助、roadmap 工具 |
| **QA** / 測試 | AI 測試生成、contract & mutation testing、flaky test 治理 |
| **DEV / RD** | Coding agent 全景、重構與 review 工具、codebase 導覽 |
| **SRE / DevOps** | Incident AI、觀測、混沌工程、DORA 度量 |
| **Platform Eng** | IDP 與 golden paths、GitOps、IaC + AI 輔助 |
| **ERP** | SAP／Odoo／Dynamics／NetSuite AI 輔助、legacy 現代化模式 |
| **Data / ML** | 資料管線、資料品質、feature store、MLOps／LLMOps |
| **EM / Tech Lead / CTO** | AI 導入策略、team topology、合規（EU AI Act、NIST） |

## 功能亮點

- **雙軌知識地圖** — 把經典軟體工程方法論與當前 AI agent 生態並列整理，而非分散收藏。
- **條目結構化** — 每則條目都有中英雙語一句話、角色 metadata、license、來源 URL 與 `last_verified` 日期。
- **機器可讀索引** — `catalog/index.json` 由文件自動生成，可供搜尋、工具與下游自動化使用。
- **保鮮自動化** — CI 檢查 metadata、索引同步、Mermaid 渲染與連結；過期條目會被列出重新驗證。
- **角色導向** — PM、QA、DEV/RD、SRE、Platform、ERP、Data、EM/CTO 都能直接找到對應工作場景。

## 數據一覽

| | |
|---|---|
| 策展條目 | **447** 條，橫跨 6 大領域 |
| 不重複來源連結 | **703** 個 — 含 51 篇 arXiv 論文、199 個 GitHub repo |
| 角色指南 | **8** 角色 — PM · QA · DEV/RD · SRE · Platform · ERP · Data · EM/CTO |
| AI 公司 | **14** 家 — Anthropic · OpenAI · Google · xAI · Mistral · Qwen · z.ai · DeepSeek 等 |
| 受驗證 Mermaid 圖 | **16** 個 |
| 條目驗證日期 | 2026-11-08 至 2026-11-09；連結另由每週 CI 複驗 |

## 快速上手

| 如果你想… | 去看 |
|---|---|
| 學習方法論（TDD、BDD、SDD、DDD、Clean Architecture⋯） | [docs/01-methodologies.md](docs/01-methodologies.md) |
| 找 agent skills 與規則（superpowers、pstack、Claude Code skills⋯） | [docs/02-agent-skills.md](docs/02-agent-skills.md) |
| 找 MCP servers、prompt 模式與 agent loops | [docs/03-mcp-prompts-loops.md](docs/03-mcp-prompts-loops.md) |
| 讀各大 AI 公司官方工程分享 | [docs/04-ai-companies.md](docs/04-ai-companies.md) |
| 依角色取得工具與方法建議 | [docs/05-roles.md](docs/05-roles.md) |
| 建立 evals、觀測與治理 | [docs/06-evals-env-governance.md](docs/06-evals-env-governance.md) |
| 查閱共用術語表 | [docs/glossary.md](docs/glossary.md) |
| 瀏覽機器可讀索引（JSON） | [catalog/index.json](catalog/index.json) |
| 貢獻或修復失效連結 | [CONTRIBUTING.md](CONTRIBUTING.md) |

## 技術決策練習：要不要讓助理審查變更？

結合[角色導覽](docs/05-roles.md)與[評估及治理](docs/06-evals-env-governance.md)，依 [Michael Nygard 的架構決策紀錄](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) 整理一次假想的試辦。

| 欄位 | 範例 |
| --- | --- |
| 背景 | 團隊常漏寫資料遷移說明，手上有十筆已知漏項的舊變更。 |
| 決策 | 請助理對十筆變更提出建議，合併權限留給人工審查者。 |
| 狀態 | 提案中。主管於第十筆完成後檢查結果。 |
| 影響 | 記錄漏報、誤報和複核所需分鐘數。回覆變快，整體審查時間仍可能增加。 |

開始前先封存答案表。若日後變更合併權限，另建決策紀錄並從舊版連過去，接手的人才能回顧原先的取捨。

## 安裝與使用

讀者不需要安裝任何東西：直接開啟 `docs/` 內需要的章節；若要建立自己的搜尋或工具，則可查詢 `catalog/index.json`。

本地維護：

```bash
git clone https://github.com/tboydar/awesome-tech-leadership.git
cd awesome-tech-leadership
python3 scripts/test_build_catalog.py
python3 scripts/build_catalog.py --check
python3 scripts/check_mermaid.py
```

腳本只依賴 Python 3 標準函式庫。完整 Mermaid 渲染驗證另需 Node.js 與 `mermaid-cli`（`npm i -g @mermaid-js/mermaid-cli`），再執行 `python3 scripts/check_mermaid.py --render`。

## 專案結構

```text
.
├── docs/                  # 六篇策展章節與術語表
├── catalog/               # 產生的索引與格式說明
├── scripts/               # 索引產生器、測試、Mermaid 檢查
├── .github/               # CI 與 issue、PR 範本
├── README.md              # English README
├── README.zh-TW.md        # 繁體中文 README
├── LICENSE                # MIT 授權與第三方內容說明
├── CONTRIBUTING.md        # 策展規則與更新流程
├── feature-plan.md        # 路線圖
└── todo.md                # 維護待辦
```

## 常見問題

**這是套件或應用程式嗎？**  
不是；本 repo 是策展知識庫，外加自動生成的機器可讀索引。

**可以重用 prompt 範例嗎？**  
可以；`docs/05-roles.md` 中標示原創的 prompt 可改寫成團隊自己的 skill，第三方連結內容仍依其原授權。

**star 數是即時的嗎？**  
不是；條目中的 star 數是驗證當日快照，不是即時數據。

**如何回報失效連結？**  
請用 broken-link issue 範本回報，或直接 PR 附上替代來源並更新 `last_verified` 日期。

## 內容地圖

```mermaid
mindmap
  root((Awesome Tech<br/>Leadership))
    方法論 Methodologies
      TDD / BDD / ATDD
      SDD 規格驅動
      Clean Architecture
      DDD 與 Event Storming
      DevOps · DORA · SPACE
      Team Topologies
    Agent Skills
      Claude Code Skills
      superpowers
      pstack
      Cursor 與 Copilot 規則
      CLAUDE.md 與 AGENTS.md
    MCP 與工具
      MCP registry 與目錄
      開發資料觀測伺服器
      MCP clients
      安全注意事項
    Prompts 與 Loops
      CoT ReAct ToT
      Plan-act-verify 迴圈
      多代理模式
      Hooks 子代理 壓縮
    AI 公司洞見
      Anthropic 與 OpenAI
      Google 與 xAI
      Mistral 與 Qwen
      z.ai 與 DeepSeek
    Evals 與治理
      LLM 與 agent evals
      觀測與成本
      EU AI Act 與 NIST
      OWASP LLM Top 10
```

## 角色導覽

```mermaid
flowchart LR
    PM[PM 產品] --> R["docs/05-roles.md → 角色章節"]
    QA[QA 測試] --> R
    DEV[DEV / RD] --> R
    SRE[SRE / DevOps] --> R
    PLAT[Platform Eng] --> R
    ERP[ERP 工程] --> R
    DATA[Data / ML] --> R
    EM[EM / CTO] --> R
    R --> M["docs/01 方法論"]
    R --> S["docs/02 Agent Skills"]
    R --> T["docs/03 MCP · Prompts · Loops"]
    R --> E["docs/06 Evals 與治理"]
    A["docs/04 AI 公司洞見"] -.供養各篇.-> M
    A -.-> S
    A -.-> T
    A -.-> E
```

## 來源與合規政策

- **只收可驗證來源** — 官方文件、官方工程部落格、開源 repo、已發表論文。
  每則條目都附 URL 與 `last_verified` 日期，嚴禁編造連結。
- **合規合法** — 僅收公開資料；開源條目標註 SPDX license；商業產品只連官方
  產品頁。第三方內容版權說明見 [LICENSE](LICENSE)。
- **雙語中立** — 英文術語保留、附繁體中文一句話；策展而非廣告。

## 持續更新機制

保鮮是自動化的，不是口號：

```mermaid
flowchart TD
    A[每週 CI 連結檢查] --> B{連結都正常?}
    B -- 是 --> C[自動關閉舊的 broken-link issue]
    B -- 否 --> D[自動開 broken-link issue<br/>附完整報告]
    D --> E[維護者或貢獻者<br/>修復條目／找替代來源]
    E --> F[PR 並更新 last_verified 日期]
    F --> G[驗證: 中繼資料 · 索引同步<br/>· Mermaid 渲染 · 連結]
    G -- 通過 --> H[合併 ✅]
    G -- 失敗 --> E
    I[超過 90 天未驗證的條目] --> J[CI 警告清單 → 重新查核]
    J --> F
```

- `python3 scripts/build_catalog.py` — 由 `docs/*.md` 重新產生 [catalog/index.json](catalog/index.json)
- `python3 scripts/build_catalog.py --check` — 驗證條目中繼資料與索引同步
- `python3 scripts/check_mermaid.py --render` — 驗證所有 Mermaid 圖皆可渲染

## 貢獻

歡迎新增資源、回報失效連結、提案新分類 — 條目格式與更新流程見
[CONTRIBUTING.md](CONTRIBUTING.md)。

## 授權

程式碼與原創內容採 [MIT](LICENSE)；收錄之第三方資料版權歸原作者所有，
開源條目依其個別 SPDX 授權使用。
