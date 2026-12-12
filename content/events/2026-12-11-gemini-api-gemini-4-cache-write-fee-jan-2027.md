---
id: 2026-12-11-gemini-api-gemini-4-cache-write-fee-jan-2027
title: "Gemini API 預告：2027-01-12 起 Gemini 4 快取寫入加價 1.25 倍，並預設至少 5 分鐘 TTL"
event_at: "2026-12-11T00:00:00Z"
verified_at: "2026-12-12T10:30:00+08:00"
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
summary: "Gemini API 更新紀錄於 2026-12-11 預告：自 2027-01-12 起，所有 Gemini 4 模型的快取寫入收服務層級基本輸入費率的 1.25 倍，並提供預設至少 5 分鐘 TTL、維持 95% 讀取折扣（0.05 倍）。"
impact_summary: "推論：前綴很少被重複讀取的呼叫，快取寫入成本可能上升；高重用的長前綴仍可能划算，宜在生效前試算。"
next_check: "確認生效日前的正式定價頁與快取文件，以及提前退出（opt out）的方式。"
next_check_at: "2027-01-05T10:00:00+08:00"
related_events:
  - 2026-12-04-gemini-api-durable-implicit-caching-gemini-4
---

## 已確認事實

- Gemini API changelog（December 11, 2026）：自 2027 年 1 月 12 日起，所有 Gemini 4 模型的快取寫入費用為服務層級基本輸入費率的 1.25 倍。
- 作為交換，快取預設有至少 5 分鐘 TTL，並維持 95% 讀取折扣（0.05 倍）。
- 頁面稱可提前退出（opt out），並連到快取文件說明。
- 讀取方式：實際讀取 changelog 頁（WebFetch，經摘要擷取）；快取文件頁僅遇到轉址，未讀到內容。

## 對我的影響（推論）

- 以下為推論：依賴隱含快取的成本模型要加入寫入費項。

## 仍待確認

- 退出機制細節、是否影響隱含快取或僅明確快取：未驗證。
- 官方定價頁上的實際數字：未驗證。
