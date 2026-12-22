---
id: 2026-12-21-github-copilot-claude-opus-5-6-sonnet-5-6-ga
title: "Claude Opus 5.6 與 Sonnet 5.6 在 GitHub Copilot GA（Opus 5.6 非 ZDR 組織預設關閉）"
event_at: "2026-12-21T00:00:00Z"
verified_at: "2026-12-22T10:30:00+08:00"
category: model
vendors: [github, anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Opus 5.6 and Claude Sonnet 5.6 in GitHub Copilot"
    url: "https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/"
    publisher: "GitHub"
impact: evaluate
summary: "GitHub 於 2026-12-21 宣布 Claude Opus 5.6（Pro+、Max、Business、Enterprise）與 Sonnet 5.6（含 Pro）在 Copilot GA，依供應商牌價計費。"
impact_summary: "推論：Business／Enterprise 管理員若要讓成員用 Opus 5.6，需審閱資料保留說明並啟用政策（非 ZDR 組織預設關閉）。"
related_events:
  - 2026-12-21-anthropic-claude-opus-5-6-sonnet-5-6-release
---

## 已確認事實

- GitHub changelog（Dec 21, 2026）：兩模型 GA，逐步推出。Opus 5.6 適用 Pro+、Max、Business、Enterprise；Sonnet 5.6 適用 Pro、Pro+、Max、Business、Enterprise。
- 可用於 VS Code、Visual Studio、Copilot CLI、cloud agent、GitHub Copilot app、github.com、GitHub Mobile、JetBrains、Xcode、Eclipse。
- 以 usage-based billing 依供應商牌價計費；頁面未列獨立倍率。
- Opus 5.6 對未取得 ZDR 的組織預設關閉，需管理員啟用政策；未 ZDR 時 Anthropic 會保留 prompt 與輸出以跑安全分類器，頁面稱不用於訓練。Sonnet 5.6 依預設模型政策自動啟用。
- 讀取方式：實際讀取該 changelog 頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：企業管理員需決定是否接受 Opus 5.6 的資料保留條件；個人 Pro 用戶只有 Sonnet 5.6。

## 仍待確認

- 具體每 token 價格：未驗證（頁面指向 Copilot 定價文件，未讀取）。
