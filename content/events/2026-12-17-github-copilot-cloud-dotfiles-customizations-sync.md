---
id: 2026-12-17-github-copilot-cloud-dotfiles-customizations-sync
title: "GitHub Copilot 雲端 agent 可經 dotfiles 同步個人 skills、custom agents 與指示"
event_at: "2026-12-17T00:00:00Z"
verified_at: "2026-12-18T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Customize GitHub Copilot in the cloud with dotfiles"
    url: "https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/"
    publisher: "GitHub"
impact: evaluate
summary: "GitHub 於 2026-12-17 宣布可把個人 Copilot 自訂（skills、custom agents、custom instructions）放進 dotfiles 倉庫的 .copilot 目錄，供雲端 session 使用。"
impact_summary: "推論：跨專案共用個人 agent 設定更容易；需留意 dotfiles 倉庫內容的權限與敏感資訊。"
related_events:
  - 2026-12-16-github-copilot-app-mcp-apps-public-preview
next_check: "確認 GitHub Enterprise Server 3.25 的支援與方案限制"
next_check_at: "2027-01-07T10:00:00+08:00"
---

## 已確認事實

- 頁面日期 2026-12-17：可把個人 skills、custom agents 與 custom instructions 推到 dotfiles 倉庫的 `.copilot` 目錄，Copilot 雲端 session 不論由何種客戶端啟動（含 github.com 與 GitHub Mobile）都會使用。
- 過去這些自訂只在本機可用，倉庫內定義的 skills／agents 也不會跟著使用者跨專案。
- 設定：建立或使用既有個人 dotfiles 倉庫；在 Copilot cloud agent 設定選擇該倉庫並開啟「Sync your customizations to the cloud」；於 Customize 頁面檢查。
- 提供範圍：github.com 與 GitHub Enterprise Cloud 現已可用；GitHub Enterprise Server 預計 3.25 支援。
- 公告未指明適用的 Copilot 方案。
- 讀取方式：實際讀取該 changelog 文章（WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：個人化的 agent 設定可在雲端與本機保持一致；dotfiles 倉庫若公開，需避免放入機密。

## 仍待確認

- 適用方案與是否有額外計費：未驗證。
