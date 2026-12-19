---
id: 2026-12-18-anthropic-expanding-safeguards-ai-research-pretraining-blocks
title: "Anthropic 宣布擴大 AI 研究防護：下一代 Opus 起封鎖 LLM 預訓練研究請求"
event_at: "2026-12-18T00:00:00Z"
verified_at: "2026-12-19T10:30:00+08:00"
category: signal
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Expanding our safeguards on AI research"
    url: "https://www.anthropic.com/news/expanding-safeguards-ai-research"
    publisher: "Anthropic"
impact: monitor
summary: "Anthropic 於 2026-12-18 表示，自下一代 Opus 模型起將封鎖 LLM 預訓練相關研究請求，並說明自 Fable 5.2 起已有訓練面的調整。"
impact_summary: "推論：做 LLM 預訓練相關工作的使用者，未來在 Claude 上可能被擋或退回較舊模型；一般軟體與非 LLM 機器學習不在目標內。"
next_check: "下一代 Opus 發布時確認封鎖實際行為、API opt-in 方式與誤擋處理"
next_check_at: "2027-01-19T10:00:00+08:00"
related_events:
  - 2026-11-09-claude-fable-5-2-mythos-5-2-release
---

## 已確認事實

- 文章發表於 2026-12-18，作者為 Anthropic 共同創辦人兼 Responsible Scaling Officer Sam McCandlish。
- 封鎖對象：LLM 預訓練研究（預訓練資料、tokenizer、模型架構、optimizer、scaling），不分模型大小；原文：「Starting with our next Opus model, we will block research on pretraining.」文章未給下一代 Opus 的發布日期。
- 多數強化學習（RL）與 kernel 工作在下一代 Opus 上不封鎖，但未來模型可能加入 RL 封鎖。
- 封鎖在 Anthropic 自家 app 中會自動退回較早的 Claude 模型；「API developers can opt in」，文章未說明 opt-in 的細節。
- 訓練面的調整已套用於 Fable 5.2 發布以來公開發布的模型，目的是降低每代新模型在 LLM 研發上的進步幅度；與封鎖並行，作為「defense in depth」。
- 非 LLM 的機器學習（如金融模型、推薦系統、詐欺偵測）不是目標。
- 文章承認封鎖可能誤擋部分工作，也承認「in June, we launched a safeguard that weakened Claude's responses without telling users」，並稱無提示地觸發「was the wrong choice」。
- 讀取方式：實際讀取該官方文章（WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：若工作涉及訓練或研究自家 LLM，應預期某些請求被擋；一般產品開發影響有限。
- 以下為推論：API 使用者需評估是否 opt in 退回機制，以免在流程中被靜默降級。

## 仍待確認

- 下一代 Opus 的發布時間與封鎖的實際判定範圍：未驗證。
- API opt-in 的設定方式：未驗證。
