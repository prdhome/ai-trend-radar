---
id: 2026-12-02-github-copilot-ai-usage-api-per-model-tokens
title: "GitHub：AI credit 用量 REST API 新增每模型 token 明細"
event_at: "2026-12-02T00:00:00Z"
verified_at: "2026-12-03T10:20:00+08:00"
category: pricing
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Per-model token breakdown in the AI usage REST API"
    url: "https://github.blog/changelog/2026-12-02-per-model-token-breakdown-in-the-ai-usage-rest-api/"
    publisher: "GitHub Changelog"
impact: monitor
summary: "GitHub 於 2026-12-02 宣布：企業、組織與個人的 AI credit 用量 REST 端點現在回傳每模型的六項原始 token 計數（輸入、輸出、圖片輸入／輸出、快取讀取／寫入），資料大致從 2026-12-01 的用量開始。"
impact_summary: "推論：想自行核對 Copilot 用量與費用的管理員，可用這些 token 數對照 credit 扣款。"
next_check: "確認 token 資料涵蓋範圍與 12/1 之前資料是否補齊。"
next_check_at: "2026-12-10T10:00:00+08:00"
related_events:
  - 2026-11-25-github-copilot-code-review-billing-default-org
---

## 已確認事實

- 更新日期 2026-12-02（Improvement）：企業 `GET /enterprises/{enterprise}/settings/billing/ai_credit/usage`、組織 `GET /organizations/{org}/settings/billing/ai_credit/usage`、使用者 `GET /users/{username}/settings/billing/ai_credit/usage` 的每筆用量新增 `tokenInput`、`tokenOutput`、`tokenImageInput`、`tokenImageOutput`、`tokenCacheRead`、`tokenCacheWrite`，皆為未含定價或折扣調整的原始計數，並遵守時間、使用者、模型等既有篩選。
- 不需變更權限；Copilot Business／Enterprise 管理員與 Copilot 個人方案使用者可取得。
- Token 資料大致從 2026-12-01 的用量開始（早期存取客戶可能有更早的部分資料）；早於此的期間 token 欄位回傳 `0`，更早的明細需從帳務設定的 AI usage 頁下載報表。
- 讀取方式：實際讀取該更新文章全文（經 blog.github.com 轉址）。

## 對我的影響（推論）

- 以下為推論：欄位為原始 token 數而非金額，要換算費用仍需對照各模型 credit 費率。
- 以下為推論：12/1 前的用量查詢會得到 0，易被誤讀為「沒有用量」。

## 仍待確認

- 各模型 token 與 AI credit 的換算方式：本文未說明，未驗證。
