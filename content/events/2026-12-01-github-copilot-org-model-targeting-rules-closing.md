---
id: 2026-12-01-github-copilot-org-model-targeting-rules-closing
title: "GitHub Copilot：組織模型目標規則預覽結束，2027-01-12 遷移並移除"
event_at: "2026-12-01T00:00:00Z"
verified_at: "2026-12-02T10:30:00+08:00"
category: pricing
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Targeted organization model rules are closing down"
    url: "https://github.blog/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/"
    publisher: "GitHub Changelog"
impact: action
summary: "GitHub 於 2026-12-01 公告 Copilot Business／Enterprise 的「目標組織模型規則」預覽結束：12/1 起未使用者不能再啟用，2027-01-12 起自動遷移剩餘規則並移除功能。"
impact_summary: "推論：用此規則控管各組織可用模型的企業，需在 2027-01-12 前自行改設各組織或企業模型設定，否則依 GitHub 的自動遷移結果為準。"
next_check: "確認 2027-01-12 自動遷移後各組織的模型啟用狀態。"
next_check_at: "2027-01-12T10:00:00+08:00"
related_events:
  - 2026-11-16-github-copilot-strict-plugin-only-customization
---

## 已確認事實

- GitHub Changelog（2026-12-01，標示 Retired）：Copilot Business 與 Enterprise 在 github.com 與 GHE.com 的「目標組織模型規則」預覽，支援於 2027-01-12 結束。
- 2026-12-01：尚未使用的企業不能再開始使用；2027-01-12：GitHub 遷移剩餘規則並移除功能。
- 遷移方式：每條啟用某模型的規則，會在規則指定的各組織把該模型設為 Enabled；若企業停用該模型，企業設定改為「Let organizations decide」，並在其他組織停用；之後所有規則（含「可選用」規則）皆移除。
- 自行遷移：在各組織模型設定或企業模型設定中設定模型，或刪除規則。
- 若使用 enterprise teams mode 預覽：規則目前無效、無需動作；僅在 2027-01-12 前關閉該模式才能自行遷移，否則規則於該日移除；之後關閉則盡力還原使用者的模型存取。
- 已讀取該公告頁全文（經 WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：自動遷移可能與原本細緻的目標規則結果不同，建議在期限前自行核對。

## 仍待確認

- 自動遷移在各種規則組合下的實際結果：公告僅給摘要規則，未驗證。
