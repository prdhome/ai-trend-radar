---
id: 2026-12-11-codex-cli-0-177-0-plugins-search-dot-conversations
title: "Codex CLI 0.177.0：Cloud 可搜尋已安裝 ChatGPT plugins、可無損切換對話與 Command Center 任務、Vim 數字計數"
event_at: "2026-12-11T00:00:00Z"
verified_at: "2026-12-11T10:30:00+08:00"
category: agent
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Codex release 0.177.0（GitHub）"
    url: "https://github.com/openai/codex/releases/tag/rust-v0.177.0"
    publisher: "OpenAI（GitHub）"
impact: monitor
summary: "OpenAI 於 2026-12-11 釋出 Codex 0.177.0（stable）：Cloud 內 /plugins 可搜尋並以 @ 提及已安裝的 ChatGPT plugins，可在對話、side chat 與 Command Center 任務間切換而不丟失輸出，OpenTelemetry 可經託管 gateway 匯出。"
impact_summary: "推論：以 Codex Cloud 與 plugins 工作的使用者可更方便切換任務；企業可評估用託管 gateway 匯出遙測。"
related_events:
  - 2026-12-09-codex-cli-0-175-0-exec-cloud-codex-cloud-removed
next_check: "確認 0.177.0 的完整 release notes 與後續 0.178.0 內容"
next_check_at: "2026-12-18T10:00:00+08:00"
---

## 已確認事實

- GitHub release 頁（標示 11 Dec，頁面未顯示年份；資產時間戳為 2026）：0.177.0 為 stable。
- 新功能：Cloud 中以 `/plugins` 搜尋已安裝的 ChatGPT plugins 並以自動完成提及；可在對話、side chat 與 Command Center 任務間切換而保留即時輸出與編輯器狀態；Vim 模式支援數字計數（如 `3w`）與新增 `P`、`X`、`S`；Dot 對話可看自動化審查卡與任務狀態；OpenTelemetry 訊號可用既有憑證經託管 gateway 匯出。
- 修正：自動壓縮期間送出的 steering 訊息會進入下一次請求；plugin 提及在重新編輯送出時保留；載入專案指示的逾時延長為五分鐘；hook 控制的 shell／patch 參數不再洩漏到模型 metadata；恢復 worker 時保留 workspace metadata 的 sandbox 保護。
- 讀取方式：實際讀取該 release 頁（WebFetch 摘要，非逐字全文）；頁面稱另有許多較小項目，未逐項核對。

## 對我的影響（推論）

- 以下為推論：屬例行功能更新，無破壞性變更被提及。

## 仍待確認

- 「Dot」「Command Center」的正式產品定義：release 頁未說明，未驗證。
- 完整 changelog 其餘項目：未讀取。
