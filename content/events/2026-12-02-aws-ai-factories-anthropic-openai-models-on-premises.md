---
id: 2026-12-02-aws-ai-factories-anthropic-openai-models-on-premises
title: "AWS AI Factories 提供 Anthropic Claude 與 OpenAI 模型（Amazon Bedrock，推論在客戶自有資料中心）"
event_at: "2026-12-02T00:00:00Z"
verified_at: "2026-12-05T10:30:00+08:00"
category: model
vendors: [aws, anthropic, openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers"
    url: "https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/"
    publisher: "AWS What's New"
impact: monitor
summary: "AWS 於 2026-12-02 宣布 AWS AI Factories 可透過 Amazon Bedrock 提供 Anthropic Claude 與 OpenAI 模型，推論在客戶自有資料中心執行，針對資安、法規與資料主權要求嚴格的工作負載。"
impact_summary: "推論：有資料主權或地端需求的組織多了一條使用 Claude／OpenAI 模型的路徑，但頁面未列價格、規模與可用地區，無法評估成本。"
next_check: "確認 AWS 或 Anthropic／OpenAI 是否公布可用模型、地區與價格。"
next_check_at: "2026-12-19T10:00:00+08:00"
related_events:
  - 2026-11-24-aws-bedrock-openai-daybreak-red-govcloud
---

## 已確認事實

- AWS What's New 頁（發布日 2026-12-02）：AWS AI Factories 現可提供 Anthropic 的 Claude 模型與 OpenAI 模型，經由 Amazon Bedrock，推論在客戶自己的資料中心執行。
- AWS AI Factories 為在客戶資料中心提供專屬、全託管 AI 基礎設施與 AWS 服務；每個 AI Factory 結合 AI 加速器、高效能網路、運算、儲存與 AWS 服務。
- 開發者使用既有的 Amazon Bedrock API 建構推理、agent、程式碼與企業 AI 應用。
- 頁面稱 AWS Nitro System 為 Trainium 與 NVIDIA GPU 提供「zero operator access」，設計上避免包含 AWS 操作人員與模型供應商在內的任何人存取敏感客戶資料。
- 頁面稱模型可用性依地理區域而異。
- 讀取方式：實際讀取該 What's New 頁全文（WebFetch）。

## 對我的影響（推論）

- 以下為推論：地端或主權雲需求的企業可將此列入評估；個人開發者通常不受影響。
- 以下為推論：「zero operator access」是設計目標描述，實際合規保證需看合約與稽核文件。

## 仍待確認

- 具體提供的 Claude 與 OpenAI 模型清單：頁面未列，未驗證。
- 可用地區、最小部署規模、價格、GA 或預覽狀態：頁面未列，未驗證。
