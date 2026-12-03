---
id: 2026-12-03-claude-code-2-1-335-mcp-add-web-interrupt-hook
title: "Claude Code 2.1.335：claude mcp add --web、Interrupt hook、/access、Linux /desktop"
event_at: "2026-12-03T00:00:00Z"
verified_at: "2026-12-03T10:20:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.335 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.335"
    publisher: "Anthropic（GitHub）"
impact: monitor
summary: "Anthropic 於 2026-12-03 釋出 Claude Code 2.1.335：新增 claude mcp add --web（以 claude.ai connector 加入遠端 MCP server，付費方案）、Interrupt hook 事件、/access、Linux 的 /desktop，並調整 computer use 核准時效與受管理環境的本地 MCP 行為。"
impact_summary: "推論：用 Enterprise 管理主控台的組織，「Allow local MCP servers」關閉時本地 MCP server 會被停用，升級前宜確認白名單。"
next_check: "確認 2.1.335 之後的版本是否調整 computer use 核准時效或本地 MCP 管理行為。"
next_check_at: "2026-12-10T10:00:00+08:00"
related_events:
  - 2026-12-01-claude-code-2-1-334-model-search-reviewmd-pricing-fields
---

## 已確認事實

- release 頁（v2.1.335，標示 03 Dec 00:17，頁面未顯示年份與時區）新增：`claude mcp add --web`（付費方案，從終端機把遠端 MCP server 加為 claude.ai connector）；`/model`、`/effort`、`/mcp`、`/advisor`、`/tui`、`/color` 的引數 Tab 補全；`/access`（檢視帳號所屬的驗證計畫，例如 Cyber Verification Program）；Linux 上的 `/desktop` 與 `claude --desktop`；`/claude-api harness-audit`。
- 新增 `Interrupt` hook 事件（turn 被中斷時觸發，並標明是人、其他 session 或系統中斷）；mod 的 `session.start` hook 內可呼叫 `on()`；`claude plugin list --json` 新增 `requiredByOrganization`。
- 變更：在 Anthropic Enterprise Admin Console 管理的組織中，「Allow local MCP servers」關閉時會停止本地 MCP server，除非管理員白名單列出；computer use 核准在 2 小時無使用後結束（剪貼簿與系統快捷鍵 30 分鐘），核准後最長 24 小時；macOS 啟用 computer use 前會先跳出警告對話框。
- 修正：MCP server 五分鐘 OAuth token 不再每次請求前都刷新；`~/.claude.json` 遇磁碟 I/O 錯誤時不再被預設值覆蓋；Windows Git Bash 長指令不再被截斷（Pro／Max）。另有大量其他修正與 VS Code 變更。
- 讀取方式：實際讀取 release tag 頁全文（WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：受管理組織若依賴本地 MCP server，升級後可能被停用，需先檢查管理員白名單。
- 以下為推論：`Interrupt` hook 可用於記錄或處理被中斷的 turn，適合有自訂 hook 流程的人評估。

## 仍待確認

- 頁面未顯示年份與時區，年份依與 2.1.334（2026-12-01）的版本順序判斷：未驗證。
- 「逐步推出」或僅限特定方案的項目實際涵蓋範圍：未驗證。
