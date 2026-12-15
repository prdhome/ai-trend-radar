---
id: 2026-12-14-npm-bypass-2fa-direct-publishing-ends-2027-02-28
title: "npm：預計 2027-02-28 終止繞過 2FA 的 token 直接發佈"
event_at: "2026-12-14T00:00:00Z"
verified_at: "2026-12-15T10:30:00+08:00"
category: signal
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "npm to end direct publishing with bypass-2FA tokens（GitHub Changelog）"
    url: "https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/"
    publisher: "GitHub"
impact: action
summary: "GitHub 於 2026-12-14 宣布 npm 目標在 2027-02-28 自動使具直接發佈權限的 bypass-2FA 細粒度 token 失效。"
impact_summary: "推論：以長效 token 發佈 npm 套件的 CI 需在期限前改用 trusted publishing 或 staged publishing。"
next_check: "確認 npm 生效日是否維持 2027-02-28，以及 staged／trusted publishing 的改善進度。"
next_check_at: "2027-01-15T10:00:00+08:00"
---

## 已確認事實

- GitHub Changelog（December 14, 2026，標籤 Retired）：npm 將終止以可繞過 2FA 的 granular access token（GAT）直接發佈。
- 生效日：npm「目標」2027-02-28；屆時自動使所有具直接發佈權限的 bypass-2FA GAT 失效。
- 受影響：以這類 token 發佈的流程，通常是自動化 CI。
- 替代方案：trusted publishing（CI 直接發佈、不用長效 token）；staged publishing（新的 bypass-2FA GAT，每次發佈由維護者以 2FA 核准）；帶 2FA 的直接發佈仍可用。
- 已讀取該 changelog 文章（經摘要擷取）。

## 對我的影響（推論）

- 以下為推論：自動發佈套件的專案應盤點現有 token，提早遷移以免 2027-02 發佈中斷。

## 仍待確認

- 日期為「目標」，是否調整：未驗證。
- trusted／staged publishing 對各 CI 平台的支援範圍：未驗證。
