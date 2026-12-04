---
id: 2026-12-03-gemini-api-interactions-mid-conversation-system-input
title: "Gemini API Interactions API：對話中途更新系統指令與工具（公開預覽）"
event_at: "2026-12-03T00:00:00Z"
verified_at: "2026-12-04T10:30:00+08:00"
category: agent
vendors: [google]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Gemini API changelog（Google AI Studio 文件）"
    url: "https://aistudio.google.com/docs/changelog"
    publisher: "Google"
impact: monitor
summary: "Google 於 2026-12-03 在 Gemini API 的 Interactions API（v1beta）公開預覽新增 system_input 步驟：可在對話中途送出新的系統指令或以 added_tools／removed_tools 更新函式工具，且不使 prompt cache 失效；支援 Gemini 4 Carbon、Neon、Hydrogen。"
impact_summary: "推論：長對話 agent 需要動態調整工具或指令時，可評估此功能以保留快取成本優勢。"
next_check: "確認 system_input 是否離開預覽或擴及其他模型。"
next_check_at: "2026-12-18T10:00:00+08:00"
related_events:
  - 2026-12-02-gemini-api-gemini-4-live-and-live-translate
---

## 已確認事實

- changelog 12 月 3 日條目：Interactions API（`v1beta`）新增 `system_input` 步驟（公開預覽），可在對話中途送出新系統指令或更新函式工具（`added_tools`、`removed_tools`），不會使 prompt cache 失效。
- 支援 Gemini 4 Carbon、Neon、Hydrogen。
- 讀取方式：實際讀取 changelog 頁（ai.google.dev 301 轉址至 aistudio.google.com/docs/changelog，WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：可減少為了換工具而重建整段對話前綴的成本。

## 仍待確認

- 快取失效的邊界條件與計費細節：未驗證。
