---
id: 2026-12-11-github-copilot-gpt-6-3-astra-ga
title: "GitHub Copilot：GPT-6.3 Astra 正式提供（Pro+、Max、Business、Enterprise）"
event_at: "2026-12-11T00:00:00Z"
verified_at: "2026-12-12T10:30:00+08:00"
category: model
vendors: [github, openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "GPT-6.3 Astra in GitHub Copilot（GitHub Changelog）"
    url: "https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/"
    publisher: "GitHub"
impact: evaluate
summary: "GitHub 於 2026-12-11 宣布 GPT-6.3 Astra 在 Copilot 正式提供（GA），適用 Pro+、Max、Business、Enterprise，依供應商牌價計費、分階段推出。"
impact_summary: "推論：Pro 與 Free 使用者頁面未列入；管理員若採預設模型啟用，新模型可能自動開放，需確認組織政策與成本。"
next_check: "確認 Copilot 文件中的實際計價倍率，以及 Pro 方案是否後續開放。"
next_check_at: "2026-12-19T10:00:00+08:00"
related_events:
  - 2026-11-17-github-copilot-gpt-6-2-astra-sol
  - 2026-12-11-openai-gpt-6-3-astra-api-video-read-persistent-reasoning
---

## 已確認事實

- GitHub Changelog（December 11, 2026；列表頁標在 12/12）：GPT-6.3 Astra 在 GitHub Copilot 正式提供，定位為 agentic coding、長時間任務與終端機工作。
- 方案：Copilot Pro+、Max、Business、Enterprise；頁面未提 Pro 或 Free。
- 計費：依供應商牌價的用量計費；頁面未給 premium request 倍率，僅指向 Copilot 的「Models and pricing」文件。
- 可用位置：VS Code、Visual Studio、Copilot CLI、Copilot 雲端 agent、Copilot app、github.com、GitHub Mobile、JetBrains、Xcode、Eclipse，於模型選擇器選用；分階段推出。
- 管理：Business／Enterprise 管理員由 Copilot 設定的模型政策控制；預設啟用模式下新模型會自動啟用，除非管理員關閉全域預設或明確停用該模型。
- GitHub 自述的早期測試：終端機任務表現持平或優於 GPT-6.2 Astra 且使用顯著較少 token 與步驟；程式碼審查抓到的真實問題數約為 GPT-6.1 Sol 的近兩倍（廠商自述，未獨立驗證）。
- 已讀取該 changelog 文章（經摘要擷取）。

## 對我的影響（推論）

- 以下為推論：Astra 單價高，在用量計費下重度 agent 使用的成本可能明顯上升，建議先看用量報表。

## 仍待確認

- 實際計價數字與倍率：未驗證（頁面未列）。
- 廠商自述的測試結果：未驗證。
