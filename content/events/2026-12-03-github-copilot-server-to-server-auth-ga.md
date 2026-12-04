---
id: 2026-12-03-github-copilot-server-to-server-auth-ga
title: "GitHub Copilot server-to-server 驗證正式推出（GA）"
event_at: "2026-12-03T00:00:00Z"
verified_at: "2026-12-04T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "GitHub Copilot server-to-server authentication is now generally available"
    url: "https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/"
    publisher: "GitHub Changelog"
impact: monitor
summary: "GitHub 於 2026-12-03 宣布 Copilot server-to-server 驗證 GA：以 Copilot SDK 建構的服務與 agent 可用短效 GitHub App installation token 代表組織運作，不需已登入使用者憑證；用量計入安裝該 App 的組織。"
impact_summary: "推論：用 Copilot SDK 自建 agent 的團隊可改用 App token，免除綁定個別使用者帳號。"
next_check: "確認文件是否列出支援的 Copilot 方案。"
next_check_at: "2026-12-18T10:00:00+08:00"
---

## 已確認事實

- 以 Copilot SDK 建構的服務與 agent 可使用短效 GitHub App installation token 代表組織，不需已登入使用者憑證；先前於 10 月為公開預覽，預覽用戶無需改設定。
- 用量歸屬並計費於安裝 App 的組織；組織的模型政策、預算與支出控制仍適用；擁有者可在 AI usage CSV 報表看到 App 歸屬用量，並可暫停或解除安裝 App 以切斷存取。
- 頁面未說明包含此功能的 Copilot 方案。
- 讀取方式：實際讀取 changelog 頁全文（github.blog 301 轉址至 blog.github.com 後以 WebFetch 讀取）。

## 對我的影響（推論）

- 以下為推論：以 App 身分運作可降低因個人離職或權限變動造成自動化中斷的風險。

## 仍待確認

- 適用的 Copilot 方案：未驗證。
- 10 月預覽公告的確切日期：本次未查，未驗證。
