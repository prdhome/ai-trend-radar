---
id: 2026-12-04-gemini-api-durable-implicit-caching-gemini-4
title: "Gemini API：Gemini 4 模型的 durable implicit caching（SSD，最長 12 小時）"
event_at: "2026-12-04T00:00:00Z"
verified_at: "2026-12-05T10:30:00+08:00"
category: pricing
vendors: [google]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Gemini API changelog（Google AI Studio 文件）"
    url: "https://aistudio.google.com/docs/changelog"
    publisher: "Google"
impact: evaluate
summary: "Google 於 2026-12-04 在 Gemini API 為 Gemini 4 模型新增 durable implicit caching：被逐出的隱含快取前綴可存入加密的持久儲存最長 12 小時，且不收額外儲存費；已核准 zero data retention 例外的專案維持記憶體內快取。"
impact_summary: "推論：長上下文或重複前綴的呼叫，快取命中機會可能提高、成本下降；使用 ZDR 例外的專案不適用。"
next_check: "確認 durable caching 是否擴及非 Gemini 4 模型，或之後加收儲存費。"
next_check_at: "2026-12-19T10:00:00+08:00"
related_events:
  - 2026-12-03-gemini-api-interactions-mid-conversation-system-input
---

## 已確認事實

- Gemini API changelog（頁面標示 December 4, 2026）：Gemini 4 模型新增 durable implicit caching（SSD）。
- 被逐出的隱含快取前綴可存入加密的持久儲存，最長 12 小時，無額外儲存費。
- 已核准 zero data retention 例外的專案，仍使用記憶體內快取。
- 讀取方式：實際讀取 changelog 頁（WebFetch，aistudio.google.com/docs/changelog，由 ai.google.dev 轉址）。

## 對我的影響（推論）

- 以下為推論：重複前綴多的 agent 或長文件問答可能受益，實際節省取決於命中率；頁面未給計費細節以外的數字。
- 以下為推論：有資料保留限制的專案需確認自己是否屬 ZDR 例外。

## 仍待確認

- 快取命中計價是否與既有隱含快取相同：頁面未說明，未驗證。
- 是否適用所有 Gemini 4 模型（Carbon、Argon、Neon、Hydrogen）：頁面僅稱「Gemini 4 models」，未驗證。
