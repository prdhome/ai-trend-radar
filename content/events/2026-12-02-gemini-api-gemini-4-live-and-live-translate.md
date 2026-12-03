---
id: 2026-12-02-gemini-api-gemini-4-live-and-live-translate
title: "Gemini API：Gemini 4 Live 與 Gemini 4 Live Translate 上線 Live API"
event_at: "2026-12-02T00:00:00Z"
verified_at: "2026-12-03T10:20:00+08:00"
category: model
vendors: [google]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Gemini API release notes（Dec 2：Gemini 4 Live、Gemini 4 Live Translate）"
    url: "https://aistudio.google.com/docs/changelog"
    publisher: "Google"
impact: evaluate
summary: "Google 於 Gemini API 更新紀錄（Dec 2）載明：gemini-4-live 與 gemini-4-live-translate 在 Live API 上線；Live 預設或 thinking_level 為 MINIMAL 時首音延遲較 Gemini 3.8 Live 快逾 3 倍，Live Translate 支援 70+ 語言，兩者價格分別與 Gemini 3.8 Live、Gemini 3.5 Live Translate 相同。"
impact_summary: "推論：做語音代理或即時翻譯的人可評估換用，價格不變而延遲降低；實際效果需自測。"
next_check: "對照官方定價頁與模型頁確認 gemini-4-live 的實際單價、配額與 Tier 3 自訂聲音資格。"
next_check_at: "2026-12-10T10:00:00+08:00"
related_events:
  - 2026-12-01-gemini-api-gemini-4-carbon-argon-standard-pricing
---

## 已確認事實

- 更新紀錄（Dec 2）：`gemini-4-live` 在 Live API 發布，結合快速的預設對話與較深的背景推理；省略 `thinking_level` 或設為 `MINIMAL` 時，首次音訊時間較 Gemini 3.8 Live 快逾 3 倍。
- 新功能：2,000+ 預設聲音、Tier 3 專案的自訂聲音複製、Proactive Video、以 `send_context_update` 於 session 中更新指令與工具、升級的電話情境 VAD；價格與 Gemini 3.8 Live 相同。
- `gemini-4-live-translate`：即時語音對語音翻譯，涵蓋 70+ 語言（4,900+ 語言對），初始等待時間約為 Gemini 3.5 Live Translate 的一半，並改善準確度與說話者回音處理；以 Voices API 建立的聲音不支援；價格與 Gemini 3.5 Live Translate 相同。
- 讀取方式：實際讀取更新紀錄頁（WebFetch 摘要，僅讀到前段；年份依頁面日期標示）。

## 對我的影響（推論）

- 以下為推論：價格與前代相同而延遲降低，對語音代理類應用可能值得做 A/B 測試。
- 以下為推論：預設「快速對話＋背景推理」的行為可能改變既有 prompt 的表現，需回歸測試。

## 仍待確認

- 具體單價與速率限制：更新紀錄只寫「與前代相同」，未驗證實際數字。
- 「快逾 3 倍」為廠商自述，未獨立驗證。
