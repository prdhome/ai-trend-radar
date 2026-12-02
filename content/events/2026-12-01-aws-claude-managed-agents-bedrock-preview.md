---
id: 2026-12-01-aws-claude-managed-agents-bedrock-preview
title: "AWS：Claude Managed Agents 在 Amazon Bedrock 開放預覽"
event_at: "2026-12-01T00:00:00Z"
verified_at: "2026-12-02T10:30:00+08:00"
category: agent
vendors: [aws, anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Managed Agents for Amazon Bedrock is now available in preview"
    url: "https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/"
    publisher: "AWS What's New"
impact: evaluate
summary: "AWS 於 2026-12-01 公告 Claude Managed Agents 在 Amazon Bedrock 進入預覽：由 AWS 營運、Anthropic 打造，供長時間多步驟代理任務使用，14 個區域，不另收費、只付模型與 AWS 資源費用。"
impact_summary: "推論：已在 AWS 上使用 Claude 的團隊，可評估以 IAM／CloudTrail 治理的託管代理，取代自建代理迴圈。"
next_check: "確認預覽是否轉 GA，以及區域與計價是否變動。"
next_check_at: "2027-01-05T10:00:00+08:00"
---

## 已確認事實

- AWS What's New（2026-12-01）：Claude Managed Agents for Amazon Bedrock 進入預覽；為 AWS 營運的全託管服務，由 Anthropic 建置並針對 Claude 調校（工具呼叫、上下文處理、重試）。
- 用途：長時間自主多步驟任務，含規劃、撰寫與執行程式、呼叫工具。
- 安全與治理：代理輸入輸出資料留在 AWS 並靜態加密；工具與程式在客戶自己的 AWS 帳號執行；以 IAM 控制存取，可用 CloudTrail 與 CloudWatch 稽核。
- 區域：14 個 AWS 區域（北美、南美、歐洲、亞太），完整清單在文件。
- 計價：Claude Managed Agents 不另收費，只付代理使用的 Claude 模型與 AWS 資源費用。
- 條款：屬 Anthropic 提供的第三方內容，適用與 Bedrock 上 Anthropic 模型相同的條款。
- 已讀取該公告頁全文（經 WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：想把 Claude 代理留在自家 AWS 帳號與既有 IAM 治理內的團隊，這是新的託管選項。
- 以下為推論：「不另收費」仍會產生模型與資源成本，需自行估算。

## 仍待確認

- 14 個區域的具體清單：公告頁未列，未驗證。
- 預覽期限制、配額與 GA 時程：未驗證。
