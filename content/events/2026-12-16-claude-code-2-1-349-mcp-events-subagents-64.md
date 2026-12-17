---
id: 2026-12-16-claude-code-2-1-349-mcp-events-subagents-64
title: "Claude Code 2.1.349：MCP 事件訂閱 beta、子代理並行上限提高到 64、sandbox 行為變更"
event_at: "2026-12-16T18:15:00Z"
verified_at: "2026-12-17T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.349 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.349"
    publisher: "GitHub（anthropics/claude-code）"
impact: evaluate
summary: "Claude Code 2.1.349 於 2026-12-16 釋出：MCP 伺服器事件訂閱（opt-in beta）、預設子代理並行上限由 20 提高到 64，並調整 sandbox 與 git 指令確認行為。"
impact_summary: "推論：大量使用子代理或 sandbox 別名的流程升級前應檢查行為變化（啟動檔不再載入專案別名、git status/diff/log 會先詢問）。"
related_events:
  - 2026-12-15-claude-code-2-1-348-code-review-hides-nits-memory-md
next_check: "確認 2.1.350／2.1.351 之後是否再調整上述行為"
next_check_at: "2026-12-21T10:00:00+08:00"
---

## 已確認事實

- release 頁顯示 v2.1.349 發佈於 16 Dec 18:15（頁面未顯示年份）。
- 新增：MCP 伺服器事件訂閱（opt-in beta，Pro／Max／Ultra）；內建「Claude Platform」plugin 可在互動式終端機搜尋 Claude API 文件（Pro／Max／Ultra 預設啟用，可在 `/plugin` 關閉）；`CLAUDE_CODE_WEB_SEARCH_MODEL` 可指定網頁搜尋用模型。
- 子代理並行上限預設由 20 提高到 64（記憶體 4 GB 以下為 32），可用 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` 覆寫。
- 行為變更：長 `sleep` 改為移到背景執行；sandbox 對未核准網站的請求立即失敗並於該輪結束後詢問；macOS／Linux sandbox 的 shell 啟動檔在空資料夾執行；`git status`／`diff`／`log` 除非在 auto mode 的受信任倉庫內，否則會先詢問。
- 移除 `/design-login`、`/design consent`、`/design revoke`（頁面說明為獨立 Claude Design 已關閉）。
- Self-hosted runner（標示 breaking）：未取得 workspace trust 的 session 會忽略與內建代理同名的倉庫代理。
- 修復多項 2.1.347／2.1.348 回歸（heredoc 誤擋、Bedrock／Google Cloud 無 Opus 時失敗等）。
- 同日另有 2.1.350、2.1.351，release 頁僅列「Bug fixes and reliability improvements」。
- 讀取方式：實際讀取 v2.1.349 release 頁全文。

## 對我的影響（推論）

- 以下為推論：提高並行上限可能增加用量與記憶體壓力，大量平行子代理的工作流需自行評估。
- 以下為推論：依賴專案內 shell 別名的 sandbox 指令可能在升級後失效。

## 仍待確認

- MCP 事件訂閱的實際可用範圍與限制：未驗證（僅讀 release 摘要，未讀 MCP 文件）。
