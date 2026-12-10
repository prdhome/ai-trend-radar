---
id: 2026-12-09-claude-code-2-1-341-sandbox-credentials-custom-headers
title: "Claude Code 2.1.341：sandbox 預設不再讀取已存登入、新增 customHeadersHelper、claude -p 防止切換帳號"
event_at: "2026-12-09T00:00:00Z"
verified_at: "2026-12-10T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.341 release notes（GitHub）"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.341"
    publisher: "Anthropic（GitHub）"
impact: monitor
summary: "Anthropic 於 2026-12-09 釋出 Claude Code 2.1.341：sandbox 內的指令預設不再讀取已存的 SSH／雲端等登入，新增 customHeadersHelper 設定，claude -p 預設不再接續其他帳號的 session，並修正多項 session、壓縮與 Remote Control 問題。"
impact_summary: "推論：依賴 sandbox 內指令存取 SSH 或雲端憑證、或用 claude -p 跨帳號 resume 的流程，升級後可能中斷，需檢查 sandbox 設定。"
next_check: "確認 Claude Desktop 管理員的 sandbox.credentials.preset 設定在後續版本是否調整。"
next_check_at: "2026-12-17T10:00:00+08:00"
related_events:
  - 2026-12-08-claude-code-2-1-340-locked-effort-level-mv-prompt
---

## 已確認事實

- release 頁（v2.1.341，標示 9 December，頁面未顯示年份）：新增 `customHeadersHelper` 設定，可用指令為模型請求加上 HTTP header（供需短效 token 的 gateway 使用）。
- 行為變更：sandbox 內的指令預設不再讀取已存的 SSH、雲端等登入；可用 `sandbox.filesystem.allowRead` 放行單一項目，或將 `sandbox.credentials.preset` 設為 `"none"` 全部放行。
- `claude -p` 在要接續另一個帳號或 API key 的 session 前會停止，需加 `--allow-account-switch` 或設 `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1`（release 頁標示為逐步推出）。
- Demo mode 與背景 session 會詢問資料夾信任；auto mode 會告知 Claude 只停止自己啟動的程式。
- 新增：Claude Code on the web 在雲端 session 重啟後自動恢復 subagent；Claude Tag 管理設定新增 github.com 儲存庫唯讀等級。
- 修正：scheduled task 偶爾在多個 session 同時執行、圖片從對話消失、壓縮失敗、auto mode 在 Sonnet 5.5／Haiku 5.5 誤拒部分動作等。
- 讀取方式：實際讀取 release 頁全文（WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：在 sandbox 內需要 git over SSH 或雲端 CLI 的自動化，升級後可能因讀不到憑證而失敗；是否放行需自行評估安全取捨。

## 仍待確認

- 逐步推出（rolling out）項目的實際生效時間：未驗證。
- Claude Desktop 管理員設定對現有部署的實際影響：未驗證。
