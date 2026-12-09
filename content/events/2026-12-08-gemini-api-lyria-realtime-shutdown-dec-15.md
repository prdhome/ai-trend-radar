---
id: 2026-12-08-gemini-api-lyria-realtime-shutdown-dec-15
title: "Gemini API：lyria-realtime-exp 與 Live Music API 將於 2026-12-15 關閉"
event_at: "2026-12-08T00:00:00Z"
verified_at: "2026-12-09T10:30:00+08:00"
category: signal
vendors: [google]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Gemini API changelog（Google AI Studio 文件）"
    url: "https://aistudio.google.com/docs/changelog"
    publisher: "Google"
impact: action
summary: "Google 於 2026-12-08 在 Gemini API changelog 公告：lyria-realtime-exp 與 Live Music API（live.music.connect）將於 2026-12-15 關閉，目前沒有即時串流的替代品。"
impact_summary: "推論：仍在使用 Live Music API 的專案須在 12/15 前移除或停用相關呼叫，並評估改用非即時的音樂生成模型。"
next_check: "確認 12/15 是否如期關閉，以及是否推出即時串流替代方案。"
next_check_at: "2026-12-15T10:00:00+08:00"
related_events: []
---

## 已確認事實

- Gemini API changelog（頁面標示 December 8, 2026）：`lyria-realtime-exp` 於 2026-12-15 關閉，Live Music API 與 `live.music.connect` 方法同日退役。
- 官方說明要求在 2026-12-15 前移除或停用 Live Music API 與 `live.music.connect` 呼叫。
- 目前沒有即時串流的替代品；非即時音樂生成可用 `lyria-3.5` 與 `lyria-3-clip-preview`。
- 讀取方式：實際讀取 changelog 頁（WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：依賴即時音樂串流的產品在 12/15 後會中斷，且短期內無同等替代。

## 仍待確認

- 退役後呼叫的錯誤行為：未驗證。
- 未來是否有即時替代方案：未驗證。
