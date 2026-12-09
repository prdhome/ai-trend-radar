---
id: 2026-12-09-codex-cli-0-175-0-exec-cloud-codex-cloud-removed
title: "Codex CLI 0.175.0：codex exec --cloud，移除 codex cloud／codex apply，-c／--config 棄用"
event_at: "2026-12-09T00:00:00Z"
verified_at: "2026-12-09T10:30:00+08:00"
category: agent
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Codex releases（GitHub）"
    url: "https://github.com/openai/codex/releases/tag/rust-v0.175.0"
    publisher: "OpenAI（GitHub）"
impact: monitor
summary: "OpenAI 於 2026-12-09 釋出 Codex CLI 0.175.0：新增 codex exec --cloud 可在腳本中執行並續接 Cloud 任務，codex cloud 與 codex apply 指令移除，-c／--config 旗標棄用並限於舊版設定鍵。"
impact_summary: "推論：腳本或 CI 使用 codex cloud／codex apply 的人，升級前需改用 codex exec --cloud，否則會失敗。"
next_check: "確認 0.176.0 正式版內容，以及 -c／--config 的完整移除時程。"
next_check_at: "2026-12-16T10:00:00+08:00"
related_events:
  - 2026-12-04-codex-cli-0-174-0-cloud-chat-agent-command-center
---

## 已確認事實

- release 頁（0.175.0，標示 Latest、Dec 9，頁面未顯示年份與時區）。
- 新增：`codex exec --cloud` 可從腳本執行 Cloud 任務、續接 Cloud 對話並以 JSON 串流結果；`/diff` 顯示整個 worktree 的 staged、unstaged 與 untracked 變更；`config.toml` 新增 `tui.max_conversation_width`；支援 Unicode 快捷鍵；`/status` 顯示自訂模型供應商回報的速率限制；Agent Plugins 可在 `plugin.json` 宣告 hooks。
- 移除／棄用：`codex cloud` 與 `codex apply` 指令移除，改用 `codex exec --cloud`；`-c`／`--config` 旗標棄用，僅限舊版設定鍵。
- 修正：圖片預覽與 WSL 貼上時 TUI 保持回應、非 ASCII 鍵盤的 Ctrl+C／Ctrl+D、`--add-dir` 保留、`--approve-for-me` 不再延續到 `/new`／`/resume` 等。
- 讀取方式：實際讀取 release 列表頁與 rust-v0.175.0 tag 頁（WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：把 Cloud 任務納入自動化腳本變得可行，但舊指令移除屬破壞性變更。

## 仍待確認

- 頁面未顯示年份：依與 0.174.0（2026-12-04）的版本順序判斷，未驗證。
