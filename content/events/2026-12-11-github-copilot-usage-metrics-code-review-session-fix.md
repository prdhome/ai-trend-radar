---
id: 2026-12-11-github-copilot-usage-metrics-code-review-session-fix
title: "GitHub Copilot 使用量指標：修正 code review 被算成雲端 agent 活動與 session 重複計數"
event_at: "2026-12-11T00:00:00Z"
verified_at: "2026-12-12T10:30:00+08:00"
category: signal
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Improvements to GitHub Copilot usage reporting（GitHub Changelog）"
    url: "https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/"
    publisher: "GitHub"
impact: monitor
summary: "GitHub 於 2026-12-11 修正 Copilot 使用量指標：code review 不再計入雲端 agent 活躍用戶，且每次 code review 在 session_count 只算一個 session，自 12/10 起的報表生效，不影響計費。"
impact_summary: "推論：若團隊以這些指標追蹤採用率，12/10 前後的數字會不連續，解讀趨勢時需留意。"
next_check: "確認 1 月 AI adoption phases 改版（v2）後的指標定義。"
next_check_at: "2026-12-26T10:00:00+08:00"
related_events:
  - 2026-12-04-github-copilot-usage-metrics-api-user-pull-request-activity
---

## 已確認事實

- GitHub Changelog（December 11, 2026）：兩項修正——(1) code review 不再計入 Copilot 雲端 agent 活動；(2) 每次 code review 在 `code_review` client 的 `session_count` 只算一次（先前背景 session 各算一次）。
- 另：沒有可用 session ID 的請求不再計入任何 client 的 `session_count`，但仍計入請求與 token 總數。
- 受影響：Copilot usage metrics API 與匯出、雲端 agent 活躍用戶數、`used_copilot_cloud_agent`（別名 `used_copilot_coding_agent`）。修正對 12/10 起的報表生效。
- 計費不受影響：請求數、token 總數與 `ai_credits_used` 不變。
- 先前日期不回溯重算，28 天／週／月合計在舊資料過期前會混合新舊口徑；部分用戶的 AI adoption phase 可能改變。
- 頁面稱 1 月將更新 AI adoption phases，新定義的報表標 `v2`，舊資料維持 `v1`。
- 已讀取該 changelog 文章（經摘要擷取）。

## 對我的影響（推論）

- 以下為推論：跨 12/10 的趨勢比較可能出現人為落差，儀表板需加註口徑變更。

## 仍待確認

- v2 定義的具體內容：未驗證（頁面僅預告）。
