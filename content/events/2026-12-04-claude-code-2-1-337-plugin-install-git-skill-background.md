---
id: 2026-12-04-claude-code-2-1-337-plugin-install-git-skill-background
title: "Claude Code 2.1.337：/plugin install 支援 git 位址、skill 可「Run in background」、auto mode 無法檢查時 -p 回傳錯誤"
event_at: "2026-12-04T00:00:00Z"
verified_at: "2026-12-05T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.337 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.337"
    publisher: "Anthropic（GitHub）"
impact: monitor
summary: "Anthropic 於 2026-12-04 釋出 Claude Code 2.1.337：終端機 /plugin install 可直接貼 git 位址或 owner/repo 安裝外掛，Desktop／雲端／Remote Control 的執行中 skill 可「Run in background」，並改為 auto mode 無法檢查動作時 claude -p 與 SDK 以 is_error: true、exit 1 結束。"
impact_summary: "推論：在 CI 或排程中以 claude -p 跑 auto mode 的人，升級後可能因新的 exit 1 行為而失敗，需先確認或用環境變數退回舊行為。"
next_check: "確認 2.1.337 之後的版本是否調整 auto mode 無法檢查時的退出行為。"
next_check_at: "2026-12-12T10:00:00+08:00"
related_events:
  - 2026-12-03-claude-code-2-1-336-admin-console-hooks-bedrock-base-url
---

## 已確認事實

- release 頁（v2.1.337，標示 December 4、19:25，頁面未顯示年份與時區，標為 Latest）：終端機新增 `/plugin install <git address>`，可貼 `git@`、`https://` 或 `owner/repo` 位址安裝外掛並立即使用。
- 新增「Run in background」：Desktop、雲端與 Remote Control 工作階段中執行中的 skill 可轉背景（第三方供應商除外）；skill frontmatter 設 `background: false` 可留在對話內。
- 新增 hooks 收到的 MCP server 詳情 `built_in` 欄位（Claude Desktop 對自家 server 設定）。
- 變更：`claude -p` 與 SDK 執行在 auto mode 無法檢查某動作時，以 `is_error: true` 與 exit 1 結束；設 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` 可退出此行為。
- 變更：`allowedMcpServers` 不再擋 Claude Code 自己的 Artifacts server；`deniedMcpServers` 與組織的 Artifacts 設定仍有效。
- 另有大量修正（背景工作階段、雲端工作階段、/plugin、VS Code、Windows 等）。
- 讀取方式：實際讀取 release tag 頁全文（WebFetch）。

## 對我的影響（推論）

- 以下為推論：自動化腳本若依賴 auto mode 在檢查失敗時仍成功結束，升級後需處理新的失敗狀態。
- 以下為推論：團隊內部分享外掛可改用 git 位址安裝，減少手動設定 marketplace 的步驟。

## 仍待確認

- 頁面未顯示年份與時區，年份依與 2.1.336（2026-12-03）的版本順序判斷：未驗證。
- 「Run in background」是否限特定方案或逐步推出：未驗證。
