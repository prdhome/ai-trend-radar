---
id: 2026-12-03-github-copilot-code-review-dependency-license-scans-preview
title: "GitHub Copilot code review 新增相依套件漏洞與授權掃描（公開預覽）"
event_at: "2026-12-03T00:00:00Z"
verified_at: "2026-12-04T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Copilot code review: Dependency vulnerability and license compliance scans"
    url: "https://github.blog/changelog/2026-12-03-copilot-code-review-dependency-scans/"
    publisher: "GitHub Changelog"
impact: evaluate
summary: "GitHub 於 2026-12-03 宣布 Copilot code review 新增兩項公開預覽掃描：PR 新增或更新套件時比對 GitHub Advisory Database 的漏洞，以及檢查套件授權；預設關閉，且每項掃描會增加 code review 消耗的 AI credits。"
impact_summary: "推論：想啟用的團隊要先估算額外 AI credits 消耗，再決定組織或儲存庫層級是否開啟。"
next_check: "確認預覽是否轉 GA，以及 AI credits 計費方式是否調整。"
next_check_at: "2026-12-18T10:00:00+08:00"
related_events:
  - 2026-11-25-github-copilot-code-review-billing-default-org
---

## 已確認事實

- 漏洞掃描：PR 新增或更新套件時，Copilot 以 GitHub Advisory Database 比對，留言列出 advisory、嚴重度與第一個修補版本；低嚴重度不回報。
- 授權掃描：比對套件授權與內建的常見允許開源授權集合，集合外者留言；無授權資訊者不標記；不使用企業自己的授權政策，在 ruleset 要求其結果才能合併的分支不執行。
- 兩項皆為公開預覽（subject to change），適用 Copilot Pro、Pro+、Max、Business、Enterprise；每項掃描會增加 code review 使用的 AI credits；預設關閉，在組織或儲存庫 Settings > Copilot > Code review 啟用，儲存庫設定覆蓋組織預設。
- 讀取方式：實際讀取 changelog 頁全文（github.blog 301 轉址至 blog.github.com 後以 WebFetch 讀取）。

## 對我的影響（推論）

- 以下為推論：授權掃描不採用企業自訂政策，合規要求嚴格的組織不宜只靠它。

## 仍待確認

- 每次掃描額外消耗的 AI credits 數量：頁面摘要未載明，未驗證。
