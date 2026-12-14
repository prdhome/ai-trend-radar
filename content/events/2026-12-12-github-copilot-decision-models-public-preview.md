---
id: 2026-12-12-github-copilot-decision-models-public-preview
title: "GitHub Copilot：Decision models 公開預覽（SDK／headless CLI 的快速分類與路由）"
event_at: "2026-12-12T00:00:00Z"
verified_at: "2026-12-14T10:30:00+08:00"
category: agent
vendors: [github, openai, microsoft]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Decision models in GitHub Copilot（GitHub Changelog）"
    url: "https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/"
    publisher: "GitHub"
impact: evaluate
summary: "GitHub 於 2026-12-12 推出 Copilot decision models 公開預覽：供 Copilot SDK 與 headless CLI 以程式方式做快速分類／路由，每次呼叫回傳各答案的機率；所有 Copilot 方案適用。"
impact_summary: "推論：若在自動化流程需要便宜快速的判斷（是否升級、選工具），可評估取代完整對話輪次；仍為預覽且官方未公布計費。"
related_events:
  - 2026-10-22-openai-decisions-api-ga
  - 2026-11-11-gemini-api-gemini-decision-1-decisions-api
next_check: "確認計費方式、速率限制與 GA 時程"
next_check_at: "2026-12-28T10:00:00+08:00"
---

## 已確認事實

- GitHub Changelog（December 12, 2026）：decision models 於公開預覽，供 Copilot SDK 與所有客戶端以程式方式使用，用於快速分類或路由（例如判斷 issue 是否需升級、選擇工具或流程、為輸出評分），不需完整對話輪次；每次呼叫對每個答案回傳機率。
- Copilot SDK：`decisions.ask` RPC 一次可對共享上下文提出最多 32 個結構化問題；`models.list` 會列出可用的 decision models，包含 `gpt-6-luna-decisions` 與 `microsoft-decision-1-1`。
- Headless CLI：`copilot -p` 搭配 `--decision`，支援布林或多選題；以 stdin 提供共享上下文，輸出為簡潔文字或 JSONL。
- 適用所有 GitHub Copilot 方案，僅限程式／headless 使用，不會出現在互動式模型選單。
- 讀取方式：實際讀取該文章頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：在自動化腳本中以機率輸出做分流，可能比完整 agent 輪次更省時間與成本；實際節省官方未提供。
- 以下為推論：與 OpenAI、Gemini 先前推出的 decisions 類 API 屬同類功能（編輯判斷，不代表因果）。

## 仍待確認

- 計費（是否消耗 premium requests／AI credits）：官方頁未提供，未驗證。
- 除 32 題上限外的速率限制，以及 GA 時程：未驗證。
