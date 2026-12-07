---
id: 2026-12-04-anthropic-measuring-capabilities-pacing-frontier
title: "Anthropic（Kaplan）發表〈Measuring model capabilities for pacing the frontier〉：主張以多指標而非單看預訓練 loss 作為前沿節奏上限"
event_at: "2026-12-04T00:00:00Z"
verified_at: "2026-12-07T10:30:00+08:00"
category: signal
vendors: [anthropic, openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Measuring model capabilities for pacing the frontier"
    url: "https://www.anthropic.com/research/measuring-capabilities-pacing-frontier"
    publisher: "Anthropic"
impact: monitor
summary: "Anthropic 於 2026-12-04 刊出 Jared Kaplan 的研究文章：回應 OpenAI 首席科學家提出的「以預訓練 loss 設共同上限」，認為 loss 有用但不足，主張合併 ECI 等整體能力指標、監控規避測試與 AI 加速 AI 研發程度。"
impact_summary: "推論：屬產業治理與節奏討論，短期不影響產品使用；可留意兩家是否就共同指標形成具體承諾。"
related_events:
  - 2026-12-05-anthropic-openai-joint-statement-cryptography-weaknesses
next_check: "留意 OpenAI 或其他實驗室是否回應、是否出現具體的共同限制或指標承諾"
next_check_at: "2026-12-21T10:00:00+08:00"
---

## 已確認事實

- Anthropic 研究頁，日期 2026-12-04，作者為共同創辦人暨首席科學官 Jared Kaplan。
- 文章稱 OpenAI 首席科學家 Jakub Pachocki 公布了 OpenAI 的預訓練 loss 趨勢，並提議實驗室採用以 loss 為基礎的「共同上限」；Kaplan 表示歡迎並公布 Anthropic 自己的預訓練 loss 曲線。
- 文章主張：loss 是強力的研究工具，但作為唯一上限偏弱；訓練算力（compute）是更差的指標（今年多數 Claude 模型使用低於 1e26 FLOPs）；大規模 RL 能在 loss 幾乎不變下大幅提升能力。
- 文章稱只限制預訓練可能促使實驗室轉向許多小而高度 RL 最佳化的模型，Kaplan 認為這可能更危險。
- 提案：合併整體能力指標（ECI）、對監控規避的內部測試，以及 AI 加速 AI 研發的程度與人類參與程度；另支持 Dario Amodei 提出的「內部模型訓練後延後數日才用於能力研發」構想。
- 文中數字（Anthropic 自述）：Claude 3.5／3.6／3.7 Sonnet 的 AECI 為 130／133／140；GPT-4o、o1、o3 的 AECI 為 127／142.5／149；兩家最強已發布模型相差約 10 個 AECI 點；對齊稽核（越低越好）Haiku 5.5 為 3.19、Sonnet 5.5 為 3.10、Opus 5.5 為 2.79、Fable 5.2 為 2.67，Kaplan 稱此為「暗示性而非結論性」。
- 讀取方式：實際讀取該文章頁全文（WebFetch）。OpenAI 一方的原文（openai.com）無法讀取，Pachocki 的提議僅依 Anthropic 文章轉述，未獨立核對。

## 對我的影響（推論）

- 以下為推論：這是治理與指標討論，對現行 API、定價或工具使用無直接影響。
- 以下為推論：若共同上限日後成真，可能影響前沿模型的發布節奏，屬長期監測項目。

## 仍待確認

- OpenAI 提議的原文內容與細節：未讀到官方原文，未驗證。
- 文中 AECI 等數字為 Anthropic 自行計算，未獨立驗證。
- 其他實驗室是否採納：未驗證。
