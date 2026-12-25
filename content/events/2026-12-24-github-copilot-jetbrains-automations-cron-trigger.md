---
id: 2026-12-24-github-copilot-jetbrains-automations-cron-trigger
title: "GitHub Copilot for JetBrains：Automations cron 排程（預覽）、遠端 session、MCP elicitation"
event_at: "2026-12-24T00:00:00Z"
verified_at: "2026-12-25T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Automations cron trigger and more in Copilot for JetBrains"
    url: "https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/"
    publisher: "GitHub"
impact: monitor
summary: "GitHub 於 2026-12-24 發布 Copilot for JetBrains 更新：Automations 新增 cron 排程（預覽）、可遠端啟動 session、支援 MCP elicitation，Assisted approvals 轉為 GA。"
impact_summary: "推論：JetBrains 使用者的 Copilot 代理功能趨近排程與遠端化，可評估是否導入。"
next_check: "確認 Automations 排程轉 GA 時間與方案限制"
next_check_at: "2027-01-08T10:00:00+08:00"
---

## 已確認事實

- 2026-12-24：GitHub 發布 Copilot for JetBrains 更新（changelog 類別為 Release）。
- Automations（預覽）：新增 cron trigger 可定時執行任務，並可從 run 詳情停止執行中的 run。
- 遠端 session：可在已連線的遠端環境直接開始對話；啟用遠端存取後，其他 Copilot 用戶端可在你的電腦上開 session；「Allow creating new sessions」預設開啟。
- 新增 MCP elicitation 回應、Network 設定中的「No proxy for」排除清單、Continue in Chat、Autopilot 於 agent mode 選單。
- Assisted approvals 對 Copilot agent sessions 已 GA；於企業管理設定啟用 sandbox 會停用本機 harness。
- 取得方式：更新 JetBrains Marketplace 的 GitHub Copilot 外掛。
- 讀取方式：實際讀取該 changelog 文章全文（WebFetch）。

## 對我的影響（推論）

- 以下為推論：cron 排程使 JetBrains 內可做週期性自動任務；「遠端 session 預設可被建立」需留意安全設定。

## 仍待確認

- 方案／計費限制：文章未說明，未驗證。
- Automations 排程何時 GA：未驗證。
