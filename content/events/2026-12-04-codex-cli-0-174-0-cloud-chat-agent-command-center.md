---
id: 2026-12-04-codex-cli-0-174-0-cloud-chat-agent-command-center
title: "Codex CLI 0.174.0：codex --cloud、Agent Command Center、推理摘要設定"
event_at: "2026-12-04T00:00:00Z"
verified_at: "2026-12-04T10:30:00+08:00"
category: agent
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Codex rust-v0.174.0 release notes"
    url: "https://github.com/openai/codex/releases/tag/rust-v0.174.0"
    publisher: "OpenAI（GitHub）"
impact: monitor
summary: "OpenAI 於 2026-12-04 釋出 Codex CLI 0.174.0：可用 codex --cloud 開啟 Cloud chat、用 codex resume --cloud 續接，Agent Command Center 合併顯示本地與 Cloud 任務，/config 可選推理摘要（Auto／Concise／Detailed／None）。"
impact_summary: "推論：同時用本地與雲端 Codex 任務的人，可評估以 Command Center 統一管理。"
next_check: "確認 0.175.0 正式版是否納入 features.tui_workspace 預設啟用或其他變更。"
next_check_at: "2026-12-11T10:00:00+08:00"
related_events:
  - 2026-12-02-codex-cli-0-173-0-statusline-onfailure-block
---

## 已確認事實

- release 頁（rust-v0.174.0，標示 04 Dec 02:05，頁面未顯示年份與時區）：可用 `codex --cloud` 開啟 Cloud chat、`codex resume --cloud` 續接，並以 `--env` 選環境。
- Agent Command Center 合併瀏覽本地與 Cloud 任務，`features.tui_workspace` 啟用時可停靠在對話旁；`/diff` 可並排檢視，檔案引用可高亮行範圍。
- `/config` 的 Sessions 可選推理摘要 Auto／Concise／Detailed／None；終端機登入新增 Google Cloud Vertex AI 與自訂閘道的引導設定；`/status` 改為分頁報告（用量、速率限制、權限）。
- 其他：遠端 plugin 壓縮檔解壓前驗證簽章；內建 ripgrep 升至 16.0.0；修正 Cloud 斷線恢復、read-only 對話續接限制、`codex exec` 核准政策等。
- 讀取方式：實際讀取 release tag 頁全文（WebFetch 摘要，頁面列出數百項內部變更，僅整理主要項目）。

## 對我的影響（推論）

- 以下為推論：Cloud chat 與本地任務同介面，降低在 CLI 與雲端間切換的成本。

## 仍待確認

- 頁面未顯示年份與時區，年份依與 0.173.0（2026-12-02）的版本順序判斷：未驗證。
- Cloud chat 的方案資格與用量計費：未驗證。
