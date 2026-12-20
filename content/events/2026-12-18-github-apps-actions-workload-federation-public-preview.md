---
id: 2026-12-18-github-apps-actions-workload-federation-public-preview
title: "GitHub Apps 支援以 Actions OIDC 權杖做工作負載聯邦驗證（公開預覽）"
event_at: "2026-12-18T00:00:00Z"
verified_at: "2026-12-20T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "GitHub Apps now trust Actions workflows as credentials"
    url: "https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/"
    publisher: "GitHub"
impact: monitor
summary: "GitHub 於 2026-12-18 公開預覽：Actions 工作流程可用 OIDC 權杖以 GitHub App 身分驗證，不必在 Actions secrets 存放靜態私鑰。"
impact_summary: "推論：用 GitHub App 權杖跑自動化（含 AI agent 流程）的團隊，之後可減少私鑰保管與輪替，但目前限制多。"
next_check: "確認是否擴大到公開 App／跨組織與其他 issuer，以及是否 GA"
next_check_at: "2027-01-20T10:00:00+08:00"
---

## 已確認事實

- changelog 日期 2026-12-18：GitHub Apps 支援 GitHub Actions 的工作負載聯邦（workload federation），公開預覽。
- 做法：組織擁有者或 App 管理者在 App 上建立 workload federation policy（指定 repository、workflow 檔、branch、event 類型）；工作流程使用 `actions/create-github-app-token` v3.5.0 以上，提供 `client-id`、省略 `private-key`，並授予 `id-token: write`。
- 符合政策時，OIDC 權杖換成短效 installation access token；權限與 repository 受 App 安裝範圍限制。全部遷移後可移除 Actions secrets 中的私鑰。
- 限制：每個 App 最多 10 條政策；每條政策只信任一個 repository 的一個 workflow 檔與一個 branch。
- 預覽範圍：僅限只能安裝在自身組織的私有 GitHub App，與同組織的工作流程；目前僅支援 GitHub Actions 為 issuer，更彈性的政策與其他 issuer 為未來規劃。
- 讀取方式：實際讀取該 changelog 文章全文（WebFetch）。

## 對我的影響（推論）

- 以下為推論：若自己的自動化流程用 GitHub App 私鑰，這是減少長期憑證的方向；因限制多，現階段僅適合評估。

## 仍待確認

- 一般可用（GA）時程：未驗證。
- 公開 App、跨組織使用與其他 issuer 的支援時間：未驗證。
