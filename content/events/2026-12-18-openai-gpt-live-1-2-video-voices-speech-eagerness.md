---
id: 2026-12-18-openai-gpt-live-1-2-video-voices-speech-eagerness
title: "OpenAI GPT-Live-1.2：語音通話支援即時視訊、新增 10 種內建語音與回應時機設定"
event_at: "2026-12-18T00:00:00Z"
verified_at: "2026-12-19T10:30:00+08:00"
category: model
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "OpenAI developer changelog"
    url: "https://developers.openai.com/changelog"
    publisher: "OpenAI"
  - title: "GPT-Live-1.2 model page"
    url: "https://developers.openai.com/api/docs/models/gpt-live-1.2"
    publisher: "OpenAI"
impact: evaluate
summary: "OpenAI 於 2026-12-18 推出 gpt-live-1.2，語音通話可傳入即時視訊；官方模型頁列有音訊 $0.05／分、含視訊 $0.07／分、待機 $0.02／分。"
impact_summary: "推論：開發語音／客服 agent 的團隊可評估視訊輸入；費用為按分鐘計費，另加後端模型與工具用量。"
related_events:
  - 2026-11-19-openai-gpt-live-1-1-standby
next_check: "確認模型頁的價格與上下文限制是否更新，以及視訊功能的實際限制"
next_check_at: "2027-01-08T10:00:00+08:00"
---

## 已確認事實

- 開發者 changelog 12/18 條目（API: v1/live/sessions）：GPT-Live-1.2 在語音通話中接受即時視訊；設定 `session.model` 為 `gpt-live-1.2`，並在 WebRTC offer 中包含視訊。
- 新增 10 種內建語音（`session.audio.output.voice`），涵蓋普通話、西班牙語（西班牙）、土耳其語、韓語、印度英語、埃及阿拉伯語等。
- Responses delegation 可設 `session.delegation.responses.include_input_audio: true`，連同逐字稿送出呼叫者最新音訊。
- `session.speech_eagerness` 可設 `low`／`medium`（預設）／`high`，控制回覆開始的時機。
- 模型頁：全雙工語音模型，輸入音訊／文字／視訊，輸出音訊／文字；價格為活躍音訊 session $0.05／分、含視訊 $0.07／分、待機 $0.02／分；後端模型與工具用量另計。模型頁未列上下文長度、快照與發布日期。
- 讀取方式：實際讀取上述兩個官方頁面（WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：視訊輸入使每分鐘費用高於純音訊（$0.07 對 $0.05），長通話需預估成本。

## 仍待確認

- 上下文長度、模型快照與正式發布日期（以 changelog 日期為事件日）：未驗證。
- 與 GPT-Live-1.1 的價格與能力差異：未驗證。
