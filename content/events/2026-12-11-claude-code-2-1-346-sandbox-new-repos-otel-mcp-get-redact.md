---
id: 2026-12-11-claude-code-2-1-346-sandbox-new-repos-otel-mcp-get-redact
title: "Claude Code 2.1.346：sandbox 唯讀保護自身程式、claude mcp get 遮蔽密鑰、OpenTelemetry 新欄位、Linux bwrap/socat 破壞性變更"
event_at: "2026-12-11T19:54:00Z"
verified_at: "2026-12-13T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.346 release notes（GitHub）"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.346"
    publisher: "Anthropic（GitHub）"
impact: monitor
summary: "Anthropic 於 2026-12-11 釋出 Claude Code 2.1.346：macOS 新增 sandbox.allowNewRepositories，sandbox 內 Claude Code 自身程式改為唯讀，claude mcp get 會以 [REDACTED] 遮蔽密鑰，Linux sandbox 改為優先使用系統的 bwrap 與 socat（標示 breaking）。"
impact_summary: "推論：在 sandbox 內執行 npm ci 或更新 Agent SDK 的流程、依賴 claude mcp get 輸出密鑰的腳本、以及 Linux 上自訂 PATH 的 sandbox 設定，升級後可能需要調整。"
related_events:
  - 2026-12-10-claude-code-2-1-345-workflow-resume-fast-mode-notice
next_check: "確認 2.1.346 之後的版本是否調整 sandbox 唯讀與 bwrap/socat 行為"
next_check_at: "2026-12-20T10:00:00+08:00"
---

## 已確認事實

- release 頁（v2.1.346，標示 11 Dec 19:54，頁面未顯示年份，頁尾為 2026）新增 macOS 的 `sandbox.allowNewRepositories`：開啟後 sandbox 內指令可在專案內 clone 或建立 git repo。
- 變更：macOS 與 Linux 的 sandbox 讓 Claude Code 自身程式保持唯讀；若專案內安裝 Claude Code 或 Agent SDK，須在 sandbox 外執行 `npm ci` 或更新該套件。
- 變更（標示 breaking，Linux）：sandbox 會啟動系統的 `bwrap` 與 `socat`，即使 `PATH` 上有其他同名程式；可用 managed 設定 `sandbox.bwrapPath`、`sandbox.socatPath` 指定其他程式。
- 變更：`claude mcp get` 隱藏 `Authorization` 等密鑰標頭與環境值，讀取它們的腳本會拿到 `[REDACTED]`。
- 新增 OpenTelemetry：`OTEL_LOG_SYSTEM_PROMPTS`（預設關閉）、span 的 `error.type`、請求設定與工具名稱；失敗的 turn 現在狀態為 error，頁面提醒檢查計算它的儀表板與警報。
- 變更：`claude -p` 在 skill 或自訂指令無法建立 prompt 時以狀態 1 結束；auto mode 會檢查 Claude 對 `PreToolUse`／`PermissionRequest` hooks 所執行腳本的編輯。
- 修正：包含 `timeout` 超過 10 分鐘的指令在 `claude -p`、Agent SDK 與雲端 session 被提前中止、刪除背景 session 時連帶刪除他人使用的 worktree 等項目（完整清單見 release 頁）。
- 讀取方式：實際讀取該 release 頁全文（WebFetch，頁面無年份）。

## 對我的影響（推論）

- 以下為推論：在 sandbox 內自動安裝或更新 Claude Code／Agent SDK 的 CI 或 routine 可能失敗，需改到 sandbox 外執行。
- 以下為推論：把 `claude mcp get` 輸出當作密鑰來源的腳本會拿到 `[REDACTED]`；本就不該依賴此用法。
- 以下為推論：監控「失敗 turn」數量的告警可能因 span 狀態改變而出現數字跳升。

## 仍待確認

- Linux 上 `bwrap`／`socat` 改變的實際影響範圍：頁面僅標示 breaking，未驗證實際行為。
- 2.1.346 之後兩個 main commit 是否影響上述行為：未讀取，未驗證。
