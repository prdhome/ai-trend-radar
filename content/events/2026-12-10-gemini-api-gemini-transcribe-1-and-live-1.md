---
id: 2026-12-10-gemini-api-gemini-transcribe-1-and-live-1
title: "Gemini API：發布 gemini-transcribe-1 與 gemini-transcribe-live-1，並將 Omni 1.1 Flash 導向 Omni 1.2 Flash"
event_at: "2026-12-10T00:00:00Z"
verified_at: "2026-12-11T10:30:00+08:00"
category: model
vendors: [google]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Gemini API changelog（Google AI Studio 文件）"
    url: "https://aistudio.google.com/docs/changelog"
    publisher: "Google"
impact: evaluate
summary: "Google 於 2026-12-10 在 Gemini API 發布 gemini-transcribe-1（最長 8 小時音訊、93 種語言、付費價低 37%）與 gemini-transcribe-live-1（Live API、88 種語言）；Gemini Omni 1.1 Flash 棄用並自當日起路由到 omni-1.2-flash。"
impact_summary: "推論：使用 gemini-3.5-transcribe 系列的語音轉文字流程可評估升級；仍用 omni-1.1-flash 的程式會被改以 1.2 Flash 計價，需更新模型字串並留意費用。"
related_events:
  - 2026-12-08-gemini-api-nano-banana-3-ga
next_check: "確認 gemini-transcribe-1 的實際單價與 gemini-3.5-transcribe 的停用時程"
next_check_at: "2026-12-18T10:00:00+08:00"
---

## 已確認事實

- Gemini API changelog（December 10, 2026）：`gemini-transcribe-1` 發布，為 `gemini-3.5-transcribe` 的直接升級，支援 Interactions API 與 `generateContent`；最長 8 小時音訊、字詞級時間戳、最多 1,000 個自訂詞彙、93 種語言；付費層價格比 `gemini-3.5-transcribe` 低 37%。
- `gemini-transcribe-live-1` 發布，為 `gemini-3.5-transcribe-live` 的升級，用於 Live API：輪替延遲更低、8 kHz／16 kHz 電話與嘈雜音訊準確度提升、支援 88 種語言、最長 10 分鐘 session 內的多輪語音編修。
- Gemini Omni 1.1 Flash 棄用：不再能於 Google AI Studio 選用；自 2026-12-10 起，API 請求改路由到 `gemini-omni-1.2-flash`，以 Omni 1.2 Flash 費率計價。
- 讀取方式：實際讀取該 changelog 頁（WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：轉錄成本可能下降，但「低 37%」的基準單價本次未讀到，實際金額需另查定價頁。
- 以下為推論：Omni 1.1 Flash 的自動改路由可能使帳單費率改變而程式無錯誤提示。

## 仍待確認

- 兩個轉錄模型的絕對單價與免費層是否提供：未驗證。
- gemini-3.5-transcribe 系列是否宣布停用日：未驗證。
