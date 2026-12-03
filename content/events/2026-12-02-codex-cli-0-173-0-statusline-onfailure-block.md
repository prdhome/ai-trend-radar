---
id: 2026-12-02-codex-cli-0-173-0-statusline-onfailure-block
title: "Codex CLI 0.173.0：hook onFailure 可阻擋工具、MCP 連線預設共用、可停用 daemon 更新"
event_at: "2026-12-02T00:00:00Z"
verified_at: "2026-12-03T10:20:00+08:00"
category: agent
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Codex rust-v0.173.0 release notes"
    url: "https://github.com/openai/codex/releases/tag/rust-v0.173.0"
    publisher: "OpenAI（GitHub）"
impact: monitor
summary: "OpenAI 於 2026-12-02 釋出 Codex CLI 0.173.0：同步 command／MCP 工具 hook 可設 onFailure 為 block、MCP 連線預設共用、管理員可用 features.daemon_updates = false 停用 daemon 更新、狀態列可置左／中／右。"
impact_summary: "推論：使用 PreToolUse hook 做安全檢查的人可讓檢查失敗時直接擋下工具；MCP 連線共用改為預設，升級後行為可能不同。"
next_check: "確認 0.173 之後的穩定版（0.175.0 目前僅有 alpha）是否調整 MCP 共用或 hook 預設。"
next_check_at: "2026-12-10T10:00:00+08:00"
related_events:
  - 2026-11-24-codex-cli-0-172-0-mcp-lazy-start-approval-reviewers
---

## 已確認事實

- release 頁（rust-v0.173.0，標示 02 Dec 02:16，頁面未顯示年份與時區）新增：自訂狀態列可靠左／置中／靠右或平均分布；終端機 Markdown 支援 Mermaid 流程圖多行箭頭標籤等；Codex 預設共用 MCP 連線，並支援要求 `initialize` 為第一個請求的舊式本地 server。
- 支援的同步 command 與 MCP 工具 hook 可設定 `onFailure` 為 `block`，`PreToolUse` 檢查失敗時不執行該工具；管理員可在受管理設定或 MDM 以 `features.daemon_updates = false` 阻擋排程與手動 daemon 更新；`config_server.oauth` 省略時自動探索 OAuth 端點。
- 修正：側欄預覽隨檔案變更更新、貼上圖片路徑會被複製為附件、執行中的 thread 會在設定重載或登入／登出後套用新的 approval 與 Guardian 政策、WebSocket 被拒絕時回報原因。另含約 90 個 PR 的內部變更（Guardian、telemetry 等）與較小的 npm 套件。
- 讀取方式：實際讀取 release tag 頁（WebFetch 摘要，含完整變更清單）。

## 對我的影響（推論）

- 以下為推論：把安全檢查寫在 PreToolUse hook 的團隊，`onFailure: block` 讓失敗時行為更保守。
- 以下為推論：MCP 預設共用連線可能影響有狀態或每次需獨立連線的 server，需自行測試。

## 仍待確認

- 頁面未顯示年份與時區，年份依與 0.172.0（2026-11-24）的版本順序判斷：未驗證。
- Guardian 相關內部變更對使用者可見行為的影響：未驗證。
