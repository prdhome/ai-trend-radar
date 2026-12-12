---
id: 2026-12-11-openai-gpt-6-3-astra-api-video-read-persistent-reasoning
title: "OpenAI 發布 GPT-6.3 Astra（API），同日推出 video_read 工具與 persistent reasoning beta"
event_at: "2026-12-11T00:00:00Z"
verified_at: "2026-12-12T10:30:00+08:00"
category: model
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "GPT-6.3 Astra model page"
    url: "https://developers.openai.com/api/docs/models/gpt-6.3-astra"
    publisher: "OpenAI"
  - title: "Video understanding guide（video_read）"
    url: "https://developers.openai.com/api/docs/guides/tools-video-understanding"
    publisher: "OpenAI"
  - title: "Persistent reasoning guide（beta）"
    url: "https://developers.openai.com/api/docs/guides/persistent-reasoning"
    publisher: "OpenAI"
  - title: "OpenAI API changelog"
    url: "https://developers.openai.com/changelog"
    publisher: "OpenAI"
impact: evaluate
summary: "OpenAI API 更新紀錄於 12/11 列出 GPT-6.3 Astra（輸入 $8／輸出 $40 每百萬 token，1,050,000 token 上下文），並同日列出 video_read 影片理解工具與最長 24 小時的 persistent reasoning beta。"
impact_summary: "推論：價格與 GPT-6.2 Astra 相同，若現用 Astra 可評估升級；video_read 與 persistent reasoning 目前僅見於 Astra，長任務成本需先小規模量測。"
next_check: "確認官方定價頁與 ChatGPT／Codex 是否同步提供 GPT-6.3 Astra，以及 persistent reasoning 是否擴及其他模型。"
next_check_at: "2026-12-19T10:00:00+08:00"
related_events:
  - 2026-11-17-openai-gpt-6-2-astra-sol-api
---

## 已確認事實

- OpenAI API 更新紀錄（developers.openai.com/changelog）12/11 有五個條目，其中三項為：GPT-6.3 Astra 發布、video_read 影片理解工具、persistent reasoning beta。模型頁未標示發布日期，日期取自更新紀錄。
- GPT-6.3 Astra（`gpt-6.3-astra`）：官方稱旗艦推理模型；上下文 1,050,000 tokens（最大輸入 922,000、最大輸出 128,000）；知識截止 2026-05-18；輸入文字／圖片／音訊、輸出文字。
- 標準價格每百萬 token：輸入 $8、快取輸入 $0.40、輸出 $40；輸入超過 272,000 token 時整個請求改用長上下文費率（輸入 $16、輸出 $60）；Batch 為標準價一半；Fast mode 為 2 倍；不支援 Ultrafast。
- 支援 Chat Completions、Responses、Batch；reasoning effort 可設 low／medium／high／xhigh／max。
- video_read：內建工具，讓模型分段檢視影片；目前僅 GPT-6.3 Astra 支援；無額外工具費，按處理的影格與音訊以標準輸入價計費；頁面未標示 beta 或 GA。
- persistent reasoning（beta，Responses API）：讓 GPT-6.3 Astra 在單一任務上比 `max` 更久，deadline 目前僅支援 `"24h"`，須搭配 `clock` 工具且不可同時設定 reasoning effort；官方註明 API 可能變動，並提醒可能增加 token 用量與成本。
- 已讀取上列三個官方頁面（經摘要擷取）；changelog 其餘兩項（healthcare model configurations、text watermarking admin controls）未展開閱讀，本事件不涵蓋。

## 對我的影響（推論）

- 以下為推論：價格與 GPT-6.2 Astra 相同，升級的取捨在於實際品質與 token 用量，而非單價。
- 以下為推論：persistent reasoning 可能讓單次任務成本難以預估，使用前宜設預算上限並用背景模式測試。

## 仍待確認

- 基準測試與實際表現：未驗證。
- 官方定價頁（`content/pricing/`）尚未核對。
- ChatGPT／Codex 是否提供 GPT-6.3 Astra：未驗證。
