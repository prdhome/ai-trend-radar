---
id: 2026-12-09-github-copilot-code-review-severity-filters-ga
title: "GitHub Copilot code review：可依嚴重度過濾留言（Severity filters）正式發布"
event_at: "2026-12-09T00:00:00Z"
verified_at: "2026-12-10T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Severity filters for GitHub Copilot code review（GitHub Changelog）"
    url: "https://github.blog/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/"
    publisher: "GitHub"
impact: evaluate
summary: "GitHub 於 2026-12-09 宣布 Copilot code review 的嚴重度過濾正式發布：儲存庫管理員可選「顯示全部（預設）」「中與高」「僅高」，過濾掉低嚴重度留言。"
impact_summary: "推論：覺得 Copilot 審查留言太雜的團隊可試「中與高」，但被過濾掉的低嚴重度問題不會出現，需自行權衡。"
next_check: "確認嚴重度分級的判定標準是否有官方文件說明。"
next_check_at: "2026-12-17T10:00:00+08:00"
related_events:
  - 2026-12-03-github-copilot-code-review-dependency-license-scans-preview
---

## 已確認事實

- GitHub Changelog（標示 December 9, 2026，分類 Improvement）：新增儲存庫設定，控制 Copilot code review 在 pull request 上發布哪些嚴重度的留言。
- 三個選項：顯示全部留言（預設，行為不變）、顯示中與高、僅顯示高。
- 設定路徑：儲存庫 Settings → Copilot → Code review；需儲存庫管理員權限。
- 適用於 github.com 上提供 Copilot code review 的儲存庫；文章列出 Copilot Pro、Pro+、Max、Business、Enterprise 方案。
- 讀取方式：實際讀取該文章頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：降低低優先建議的噪音可能讓審查更聚焦，但實際效果與誤過濾風險未驗證。

## 仍待確認

- 「低／中／高」的判定標準：未驗證。
- 是否適用 GitHub Enterprise Server 或其他部署：未驗證。
