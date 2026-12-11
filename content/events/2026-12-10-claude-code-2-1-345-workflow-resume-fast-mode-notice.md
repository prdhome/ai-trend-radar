---
id: 2026-12-10-claude-code-2-1-345-workflow-resume-fast-mode-notice
title: "Claude Code 2.1.345：可續跑失敗 workflow、密碼學訊息自動換模型、Workforce Identity／Entra 登入、Claude Tag 於 Slack 正式發布"
event_at: "2026-12-10T00:00:00Z"
verified_at: "2026-12-11T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.345 release notes（GitHub）"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.345"
    publisher: "Anthropic（GitHub）"
impact: monitor
summary: "Anthropic 於 2026-12-10 釋出 Claude Code 2.1.345：/workflows 可用 p 續跑失敗或停止的 workflow，被判定為密碼分析的訊息會自動換用較舊模型，新增 Vertex／Foundry 企業登入，並調整 auto mode 與 plan mode 行為。"
impact_summary: "推論：用 auto mode 搭配 sandbox 或 hooks 核准的自動化行為可能改變，升級前應檢查；Fable 5.2／Opus 5.5 的密碼學相關提示可能被切到前一版模型。"
related_events:
  - 2026-12-09-claude-code-2-1-341-sandbox-credentials-custom-headers
next_check: "確認 auto mode 變更對既有 hooks 核准流程的實際影響"
next_check_at: "2026-12-18T10:00:00+08:00"
---

## 已確認事實

- release 頁（v2.1.345，標示 10 Dec，頁面未顯示年份）新增：`/workflows` 以 `p` 續跑失敗或停止的 workflow（已完成的 agent 不重跑）；fullscreen 模式 Shift-click 選取文字；訂閱者啟動與 `/fast` 顯示「fast mode 使用 usage credits」提示。
- 新增：被 safeguards 判定為密碼分析（cryptanalysis）的訊息自動換模型——Fable 5.2 換為 Fable 5.1，Opus 5.5 換為 Opus 5。
- 新增：`/login` 支援 Workforce Identity（Vertex AI）與 Microsoft Entra ID（Foundry），僅限用 Anthropic Enterprise Admin Console 管理的組織；管理員需先在身分提供者註冊以 `/gateway-sign-in/callback` 結尾的 redirect 位址。
- 變更：auto mode 忽略 skill／command／agent hooks 的核准（設定與 plugin 中的 hooks 仍可核准），且對 sandbox 內 Bash 指令照一般規則檢查，`sandbox.autoAllowBashIfSandboxed` 不再核准；`/release-notes` 改名 `/changelog`；plan mode 由 Claude 判斷是否使用 Explore／Plan agents。
- 修正：`npm install`（Node.js 18、20）曾安裝到 2.1.197，現會安裝目前版本；另含多項 MCP、plugin、subagent、Remote Control 與 Windows 修正。
- 註記：release 頁稱 Claude Tag in Slack 在 Team 與 Enterprise 方案由 beta 轉為正式發布。
- 讀取方式：實際讀取該 release 頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：依賴 hooks 自動核准或 `autoAllowBashIfSandboxed` 的 auto mode 工作流，升級後可能開始出現授權詢問。
- 以下為推論：密碼學相關的研究或安全工作可能被切到前一版模型，結果品質可能不同。

## 仍待確認

- 密碼分析判定的具體範圍：頁面未說明，未驗證。
- 與 2.1.342–2.1.344 之間的差異：本次未讀取，未驗證。
