---
id: 2026-11-29-aws-workspaces-agentic-preview
title: "Amazon WorkSpaces 推出 agentic 功能預覽：每位使用者的 WorkSpace 內建沙箱 AI agent"
event_at: "2026-11-29T00:00:00Z"
verified_at: "2026-11-30T10:30:00+08:00"
category: agent
vendors: [aws]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Amazon WorkSpaces lets people and AI agents collaborate side by side (Preview)"
    url: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-workspaces-agentic-preview/"
    publisher: "AWS What's New"
impact: monitor
summary: "AWS 於 2026-11-29 宣布 Amazon WorkSpaces agentic 功能預覽：每位使用者的 WorkSpace 內含依角色設定的 AI agent，在沙箱中執行，模型走客戶帳號的 Amazon Bedrock；預覽期間不額外收費。"
impact_summary: "推論：已在用 WorkSpaces 的組織可評估把 agent 放進受管桌面；但目前僅預覽、單一區域，不宜直接用於正式環境。"
next_check: "確認此功能是否進入 GA、擴及更多區域，以及預覽結束後的收費方式。"
next_check_at: "2026-12-14T10:00:00+08:00"
related_events: []
---

## 已確認事實

- AWS What's New 公告（2026-11-29）宣布 Amazon WorkSpaces agentic 功能預覽：每位使用者的 WorkSpace 內含依角色設定、受組織政策管理的 AI agent；使用者可透過聊天、終端機或完整桌面與 agent 互動，agent 在 WorkSpace 內的沙箱執行，只能存取任務所需的檔案與工具。
- 管理員可指派依角色預先設定的 WorkSpaces、選擇各角色可用的 Amazon Bedrock 模型、連接 GitHub、Asana 等核准工具、發布組織標準為可重用的 skills 與工作流程，並設定 agent 的網路、檔案與工具政策。
- 模型用量經客戶 AWS 帳號中的 Amazon Bedrock 計費與控管；模型與連接器憑證不存放在 WorkSpace；用量紀錄可送到 CloudWatch、S3 或 Data Firehose；請求透過跨區域推論在美國區域處理。
- 僅預覽，區域為 US East (Ohio)（公告內主控台連結指向 us-east-1，設定時需確認區域）；預覽期間不另收費，仍照一般費率計 WorkSpaces 與 Bedrock 用量。
- 已讀取該公告頁（以工具擷取，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：這是把 agent 以受管桌面形式交付給一般員工的作法，企業 IT 可能因此把 agent 治理（模型白名單、連接器、政策）納入 WorkSpaces 管理流程。
- 以下為推論：預覽階段功能與計費可能變動，建議僅在非正式環境試用。

## 仍待確認

- 預覽結束後的定價與 GA 時程：公告未說明，未驗證。
- 可選用的具體 Bedrock 模型清單：公告未列出，未驗證。
