---
id: 2026-12-11-codex-cli-0-177-3-gpt-6-3-astra-default-bedrock-vertex
title: "Codex CLI 0.177.3：GPT-6.3 Astra 成為內建目錄預設模型，並可用於 Amazon Bedrock 與 Google Vertex AI"
event_at: "2026-12-11T00:00:00Z"
verified_at: "2026-12-13T10:30:00+08:00"
category: agent
vendors: [openai, aws, google]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Codex release 0.177.3（GitHub）"
    url: "https://github.com/openai/codex/releases/tag/rust-v0.177.3"
    publisher: "OpenAI（GitHub）"
impact: monitor
summary: "OpenAI 於 2026-12-11 釋出 Codex 0.177.3：GPT-6.3 Astra 成為內建模型目錄的預設模型，並可在 Amazon Bedrock 與 Google Vertex AI 使用；Bedrock 與 Vertex AI 上會隱藏不支援的 Persistent reasoning 選項，Vertex AI 另隱藏 Fast mode。"
impact_summary: "推論：透過 Bedrock 或 Vertex AI 使用 Codex 的團隊可直接用 GPT-6.3 Astra，但 Persistent reasoning 與 Fast mode 在這些平台上可能受限。"
related_events:
  - 2026-12-11-codex-cli-0-177-0-plugins-search-dot-conversations
  - 2026-12-11-openai-gpt-6-3-astra-api-video-read-persistent-reasoning
next_check: "確認 Bedrock 與 Vertex AI 官方頁面對 GPT-6.3 Astra 的供應與限制說明"
next_check_at: "2026-12-20T10:00:00+08:00"
---

## 已確認事實

- release 頁（rust-v0.177.3，標示 11 December，頁面未顯示年份）新增：GPT-6.3 Astra 是內建模型目錄的預設模型，且可在 Amazon Bedrock 與 Google Vertex AI 使用（PR #67276）。
- 修正：Bedrock 與 Vertex AI 上不支援的 Persistent reasoning 選項會被隱藏，Vertex AI 上 Fast mode 也會隱藏。
- 同日另有 0.177.1、0.176.1；12/12 的 0.177.4 標示 Latest，但頁面未附說明，內容未驗證。
- 讀取方式：實際讀取 0.177.3 release 頁全文（WebFetch）；releases 列表頁用於確認日期。

## 對我的影響（推論）

- 以下為推論：以 Bedrock 或 Vertex AI 作為模型來源的企業環境，升級 CLI 後即可改用 GPT-6.3 Astra。
- 以下為推論：預設模型更換可能改變既有使用者的成本與行為，升級前應確認設定是否固定模型。

## 仍待確認

- Bedrock 與 Vertex AI 上 GPT-6.3 Astra 的定價與區域供應：本次未讀取雲端廠商頁面，未驗證。
- 0.177.4 的內容：頁面無說明，未驗證。
