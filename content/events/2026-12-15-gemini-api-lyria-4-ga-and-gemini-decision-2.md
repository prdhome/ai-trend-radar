---
id: 2026-12-15-gemini-api-lyria-4-ga-and-gemini-decision-2
title: "Gemini API：Lyria 4 GA、Gemini Decision 2 發布"
event_at: "2026-12-15T00:00:00Z"
verified_at: "2026-12-16T10:30:00+08:00"
category: model
vendors: [google]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Gemini API 更新紀錄（Dec 15, 2026）"
    url: "https://aistudio.google.com/docs/changelog"
    publisher: "Google AI Studio"
impact: evaluate
summary: "Gemini API 於 2026-12-15 公告 lyria-4 正式推出（付費層、每次請求 $0.10）並釋出 gemini-decision-2。"
impact_summary: "推論：使用 Lyria RealTime 者已必須改用 lyria-4 等非即時模型；需要音樂生成的專案可評估 lyria-4 成本。"
related_events:
  - 2026-12-08-gemini-api-lyria-realtime-shutdown-dec-15
---

## 已確認事實

- `lyria-4` 正式推出（generally available），僅付費層，每次請求 $0.10（含每次編輯回合）。
- 輸出 48 kHz 立體聲歌曲，預設 MP3、可選 WAV；新增器樂音訊參考、反覆歌曲與 stem 編輯、自動加入 SynthID 與 C2PA 來源資訊。
- `gemini-decision-2` 與 Gemini Decision 1 一同在 Decisions API（v1beta）提供，可評估文字、影像、影片、音訊與 PDF，輸出零 token，回傳 yes/no 機率與信心分數。
- `lyria-realtime-exp`、Live Music API（BidiGenerateMusic）與 `live.music.connect` 已關閉，不會改道，呼叫會失敗；替代為 lyria-4、lyria-3.5 或 lyria-3-clip-preview。
- 已讀取該更新紀錄頁（經摘要擷取，頁面日期為 Dec 15, 2026）。

## 對我的影響（推論）

- 以下為推論：lyria-4 單價以官方頁為準；實際成本取決於用法，需自行試算。

## 仍待確認

- Decision 2 的定價與額度：未驗證（頁面未列）。
- 此連結為整頁 changelog，之後內容會更新，日後核對需看 Dec 15 條目。
