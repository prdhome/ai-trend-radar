---
id: 2026-12-08-gemini-api-nano-banana-3-ga
title: "Gemini API：gemini-nano-banana-3 正式發布（透明 PNG、圖層分解、8K 放大、分層 SVG）"
event_at: "2026-12-08T00:00:00Z"
verified_at: "2026-12-09T10:30:00+08:00"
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
summary: "Google 於 2026-12-08 在 Gemini API 推出 gemini-nano-banana-3（付費層 GA）：支援透明 PNG、圖層分解、物件分割、密集視覺感知圖、最高 8K 放大、分層 SVG 與遮罩編輯；gemini-nano-banana-2.1 持續提供，未宣布停用日。"
impact_summary: "推論：做圖像生成或編輯的開發者可評估升級；價格與配額本次未讀到，需另行核對。"
next_check: "確認 gemini-nano-banana-3 的定價與 nano-banana-2.1 的停用時程。"
next_check_at: "2026-12-16T10:00:00+08:00"
related_events:
  - 2026-10-06-gemini-nano-banana-2-1-ga
---

## 已確認事實

- Gemini API changelog（頁面標示 December 8, 2026）：`gemini-nano-banana-3` 於付費層正式發布，用於圖像生成與編輯。
- 新功能：透明 PNG 輸出、圖層分解、物件分割、密集視覺感知圖、最高 8K 放大、分層 SVG 輸出、遮罩編輯。
- `gemini-nano-banana-2.1` 仍可使用，未宣布停用日期。
- 讀取方式：實際讀取 changelog 頁（WebFetch 摘要，aistudio.google.com/docs/changelog）。

## 對我的影響（推論）

- 以下為推論：圖層與 SVG 輸出可能減少後製工作，但實際品質未驗證。

## 仍待確認

- 定價、配額與免費層可用性：未驗證。
- 是否有獨立的官方公告頁：未驗證。
