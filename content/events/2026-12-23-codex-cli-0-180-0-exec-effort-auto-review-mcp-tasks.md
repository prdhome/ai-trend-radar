---
id: 2026-12-23-codex-cli-0-180-0-exec-effort-auto-review-mcp-tasks
title: "Codex CLI 0.180.0：exec/review 支援 --effort、workspace-write 預設自動審核、可追蹤長時間 MCP 任務"
event_at: "2026-12-23T00:00:00Z"
verified_at: "2026-12-23T10:30:00+08:00"
category: agent
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Codex rust-v0.180.0 release notes"
    url: "https://github.com/openai/codex/releases/tag/rust-v0.180.0"
    publisher: "GitHub (openai/codex)"
impact: evaluate
summary: "Codex 0.180.0 穩定版（12/23）讓 codex exec／review 可用 --effort，符合條件的 workspace-write 工作階段預設自動審核核准，並支援追蹤長時間 MCP 任務。"
impact_summary: "推論：用 codex exec 自動化的流程可直接調整推理強度；預設自動審核改變核准行為，升級前需確認政策設定。"
related_events:
  - 2026-12-17-codex-cli-0-179-0-sandbox-retry-approval-symlink
---

## 已確認事實

- Release 頁顯示 0.180.0 於 12/23 發布（頁面未標年份；頁面資產時間戳為 2026-12-23）。
- 新功能：`codex exec`、`codex review` 接受 `--effort`；本機執行另有 `--verbosity`、`--reasoning-summary`，並可設定 service tier、approval reviewer、web search、memory reads。
- 符合條件的 `workspace-write` 工作階段預設啟用自動核准審核，除非自行選定 reviewer 或受管理政策覆蓋。
- Codex 可追蹤長時間 MCP 任務直到完成，TUI 與 `codex exec` 顯示即時進度；回合進行中可開新工作階段、resume 或開設定。
- 修正：`/export` 遺漏訊息、Cloud thread 重送訊息、自動壓縮未計入新 prompt、Windows 外部編輯器按鍵、RTL 渲染、Linux sandbox 跨 symlink／bind mount 權限。
- 讀取方式：實際讀取該 release tag 頁（WebFetch 摘要，非逐條核對 ~200 個 commit）。

## 對我的影響（推論）

- 以下為推論：預設自動審核會改變既有 workspace-write 流程的核准提示，升級後應先在非關鍵專案觀察。

## 仍待確認

- 「符合條件」的具體資格與自動審核的判斷標準：未驗證。
- 完整 changelog 逐條內容：未驗證。
