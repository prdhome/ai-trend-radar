---
id: 2026-12-01-aws-amazon-ergo-open-weight-bedrock
title: "AWS：Amazon Ergo 開放權重軟體工程模型登陸 Amazon Bedrock"
event_at: "2026-12-01T00:00:00Z"
verified_at: "2026-12-02T10:30:00+08:00"
category: model
vendors: [aws]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Amazon Ergo open weight foundation model is now available on Amazon Bedrock"
    url: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/"
    publisher: "AWS What's New"
impact: monitor
summary: "AWS 於 2026-12-01 公告 Amazon Ergo（面向軟體工程與代理工作流程的開放權重模型）已在 Amazon Bedrock 提供，並可在 SageMaker AI 微調；公告未列價格。"
impact_summary: "推論：想要可自管權重、低成本程式代理模型的 AWS 用戶可列入評估，但缺乏價格與基準資料前無法比較。"
next_check: "確認 Ergo 的 Bedrock 定價與第三方基準。"
next_check_at: "2026-12-16T10:00:00+08:00"
---

## 已確認事實

- AWS What's New（頁面標示 2026-12-01，網址路徑含 2026/11）：Amazon Ergo 為用於軟體工程與代理工作流程的開放權重基礎模型，現已在 Amazon Bedrock 提供。
- 官方描述用途：開發新功能、除錯與程式現代化、自動化多步驟流程；稱任務完成快、單一任務成本低。
- 可取得權重以自訂與選擇部署位置；可在 SageMaker AI 以自有資料微調，提供現成 recipe。
- Bedrock 上：零資料保留與零營運者存取（受自動濫用偵測約束）、提示與輸出不用於訓練；AWS 對 GA 的 Amazon 模型輸出提供 IP 賠償。
- 推論路由：US 跨區（美東維吉尼亞／俄亥俄、美西奧勒岡／北加州）；全域跨區可路由至含歐洲與亞太的已啟用區域；不在中國提供。
- 公告未包含價格。
- 已讀取該公告頁全文（經 WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：「低成本」「快」為官方行銷用語，未驗證，需自行測試。
- 以下為推論：開放權重讓有資料主權需求的團隊多一個選項。

## 仍待確認

- 價格、上下文長度、授權條款與基準表現：公告未載，未驗證。
