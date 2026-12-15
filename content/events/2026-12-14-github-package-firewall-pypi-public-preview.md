---
id: 2026-12-14-github-package-firewall-pypi-public-preview
title: "GitHub package firewall 支援 PyPI（公開預覽）"
event_at: "2026-12-14T00:00:00Z"
verified_at: "2026-12-15T10:30:00+08:00"
category: signal
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Package firewall now supports Python packages（GitHub Changelog）"
    url: "https://blog.github.com/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/"
    publisher: "GitHub"
impact: monitor
summary: "GitHub package firewall 於 2026-12-14 從僅 npm 擴及 PyPI 套件，於 GitHub Enterprise Cloud 公開預覽，預覽期間免費。"
impact_summary: "推論：使用 GitHub Enterprise Cloud 且大量依賴 Python 套件的組織可評估用它擋惡意或過新的套件。"
next_check: "預覽結束後的計價與 GA 時程。"
next_check_at: "2027-01-15T10:00:00+08:00"
---

## 已確認事實

- GitHub Changelog（December 14, 2026）：package firewall 現在依企業政策檢查來自 PyPI 的 Python 套件；先前僅涵蓋 npm。
- 用法：將 Python 套件管理器指向企業的 package firewall 端點，每個套件安裝前檢查。
- 政策選項：封鎖已知惡意軟體公告的套件；封鎖達指定嚴重度以上漏洞的套件；要求最低套件年齡；封鎖 attestation 降級。
- 管理員可允許／封鎖特定套件並在企業設定審核例外申請。
- 供應：GitHub Enterprise Cloud（含資料落地）公開預覽，預覽期間免費。
- 已讀取該 changelog 文章（經摘要擷取）。

## 對我的影響（推論）

- 以下為推論：「最低套件年齡」等政策可降低供應鏈攻擊風險，但可能延遲採用新版本，需評估對開發流程的影響。

## 仍待確認

- 預覽後的價格：未驗證（頁面僅說預覽期間免費）。
- 是否支援 GitHub Enterprise Server：未驗證。
