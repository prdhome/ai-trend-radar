---
id: 2026-11-29-aws-iam-credential-broker-preview
title: "AWS IAM Credential Broker 公開預覽：替應用程式與 AI agent 代管外部系統的 OAuth 憑證"
event_at: "2026-11-29T00:00:00Z"
verified_at: "2026-11-30T10:30:00+08:00"
category: agent
vendors: [aws]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "AWS IAM Credential Broker public preview"
    url: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/"
    publisher: "AWS What's New"
impact: monitor
summary: "AWS 於 2026-11-29 推出 IAM Credential Broker 公開預覽：讓應用程式與 AI agent 透過既有身分提供者取得 Snowflake、Salesforce 等外部系統的短效 OAuth token／API key，預覽期間不額外收費。"
impact_summary: "推論：需要讓 agent 代表使用者存取多個外部 SaaS 的團隊，可評估用它取代自建 OAuth／憑證處理；仍為預覽，採用前先看文件與預覽後費用。"
next_check: "確認 GA 時程、預覽結束後的定價，以及支援的 provider 範本範圍。"
next_check_at: "2026-12-14T10:00:00+08:00"
related_events:
  - 2026-11-29-aws-workspaces-agentic-preview
---

## 已確認事實

- AWS What's New 公告（2026-11-29）：IAM Credential Broker 進入公開預覽，讓應用程式與 AI agent 存取 Snowflake、Databricks、Salesforce 及 Azure、GCP 上的服務，不必在每個應用程式自行實作 OAuth 與憑證處理。
- 透過既有身分提供者（如 Okta、Microsoft Entra ID、Auth0）取得憑證，與 IAM 並用，同一工作負載可用單一身分存取 AWS 與外部資源。
- 以同一組 API 發放 OAuth access token 與 API key；支援 machine-to-machine（client credentials）、user-delegated（authorization code）、on-behalf-of（token exchange）三種 OAuth 流程；有各廠商的 provider 範本，也可設定其他 OAuth provider。
- 憑證存放在 broker 中，應用程式只拿到短效 token；使用者核准一次，token 於背景更新；agent 代表使用者行動時只使用該使用者的權限，外部系統可執行並稽核。
- 在所有 AWS 商業區域公開預覽；預覽期間無額外費用，公告未說明預覽後定價。
- 已讀取該公告頁（以工具擷取，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：把 agent 的外部憑證集中管理，可降低長效密鑰散落在程式碼與環境變數的風險，但實際安全性取決於身分提供者與政策設定，未驗證。
- 以下為推論：預覽期間 API 與計費可能調整，不宜直接綁進正式流程。

## 仍待確認

- GA 時程與預覽後定價：公告未說明，未驗證。
- 支援的 provider 範本完整清單：公告僅列舉部分，未驗證。
