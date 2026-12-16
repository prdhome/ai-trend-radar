---
id: 2026-12-15-github-copilot-code-review-max-adaptive-scans-ga-holiday-discount
title: "GitHub Copilot code review：Max／Adaptive 與三種掃描 GA、Adaptive 自動審查 7 折"
event_at: "2026-12-15T00:00:00Z"
verified_at: "2026-12-16T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Copilot code review: Max, Adaptive, security scans generally available, new 30% off discount"
    url: "https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/"
    publisher: "GitHub"
impact: action
summary: "GitHub 於 2026-12-15 讓 Copilot code review 的 Adaptive、Max、Secret Protection AI Scan、依賴漏洞與授權檢查 GA，並對 Adaptive 自動審查提供 12/31 前 30% 折扣。"
impact_summary: "推論：2027-01-14 起預設改為 Adaptive 可能升高 AI credits 用量；想維持 Balanced 的組織需自行設定。"
next_check: "2027-01-14 預設改為 Adaptive 是否如期生效。"
next_check_at: "2027-01-15T10:00:00+08:00"
related_events:
  - 2026-12-03-github-copilot-code-review-dependency-license-scans-preview
  - 2026-12-09-github-copilot-code-review-severity-filters-ga
---

## 已確認事實

- GA 項目：Adaptive review effort、Max review effort、Secret Protection AI Scan、Dependency vulnerabilities、License compliance。
- 折扣：2026-12-15 至 12-31（太平洋時間）派發的 Adaptive 自動審查少 30%；手動審查與 Lite／Balanced／Max 自動審查不適用。
- Adaptive 依 PR 複雜度與風險選 Lite／Balanced／Max，不會超過企業／組織／儲存庫設定的上限。
- 2027-01-14 起內建預設由 Balanced 改為 Adaptive（僅在無其他設定決定層級時）。
- 預覽期間儲存的 Max／Adaptive／掃描設定現在生效，即使組織曾關閉預覽功能，因此審查可能用更多 AI credits。
- 官方估計每次審查平均成本約 Lite $0.25、Balanced $1.50、Max $10（AI credits，USD）。
- 三種掃描預設關閉，於 Copilot > Code review 設定啟用；License compliance 使用內建允許清單，非企業自訂政策。
- 已讀取該 changelog 文章全文。

## 對我的影響（推論）

- 以下為推論：啟用前先估算 credits；折扣只涵蓋 Adaptive 自動審查。

## 仍待確認

- Max 實際成本與品質：未驗證（僅官方估計值）。
- 折扣完整條款在 gh.io/ccr-holiday-promotion-2026：未讀取。
