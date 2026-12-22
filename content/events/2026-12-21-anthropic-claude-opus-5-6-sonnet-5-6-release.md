---
id: 2026-12-21-anthropic-claude-opus-5-6-sonnet-5-6-release
title: "Anthropic 發布 Claude Opus 5.6 與 Sonnet 5.6（價格與 5.5 相同）"
event_at: "2026-12-21T00:00:00Z"
verified_at: "2026-12-22T10:30:00+08:00"
category: model
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Introducing Claude Opus 5.6 and Claude Sonnet 5.6"
    url: "https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6"
    publisher: "Anthropic"
impact: evaluate
summary: "Anthropic 於 2026-12-21 發布 Claude Opus 5.6（$4／$20 每百萬 token）與 Sonnet 5.6（$2／$10），價格與 5.5 相同，並於 Claude 各付費方案與 AWS、Google Cloud、Microsoft Foundry 提供。"
impact_summary: "推論：同價位升級，使用 5.5 的團隊可評估遷移；Sonnet 5.6 在 Claude Code 預設 effort 下成本約高 10%，且 thinking 為強制開啟，需檢查既有設定。"
related_events:
  - 2026-09-22-claude-opus-5-5-release
  - 2026-09-28-claude-sonnet-5-5-release
next_check: "核對 Opus 5.6 fast mode 於 Claude Platform 上線時間與官方定價頁是否收錄 5.6"
next_check_at: "2027-01-08T10:00:00+08:00"
---

## 已確認事實

- Anthropic 公告頁（Dec 21, 2026）：發布 `claude-opus-5-6` 與 `claude-sonnet-5-6`。
- 價格（Claude Platform）：Opus 5.6 $4 輸入／$20 輸出（每百萬 token），Sonnet 5.6 $2／$10，頁面稱與前代相同。Opus 5.6 fast mode $8／$40、最高約 2.5 倍速，Google Cloud 已提供，Claude Platform「coming soon」。
- 供應：Claude Platform、AWS、Google Cloud、Microsoft Foundry；Claude 各付費方案皆可用，Sonnet 5.6 成為 Free 方案預設。兩者 thinking 恆為開啟，關閉 thinking 的請求會回錯誤。
- 公告頁列出的自家基準：Opus 5.6 在 FrontierCode 2.0 Main 57.6%（5.5 為 47.3%）、Terminal-Bench 4.1 73.0%（69.2%）；Sonnet 5.6 為 52.1%（42.2%）與 67.9%（Sonnet 5.5 為 68.8%，略低）。基準為廠商自報。
- 假期優惠：合格方案用量最多 2 倍，Dec 21 至 Jan 3 16:00 PT。
- 公告頁未宣布任何停用；Opus 5.5 與 Sonnet 5.5「remain available」。公告頁未明載 context window（Claude Code release notes 稱 1M）。
- 讀取方式：實際讀取公告頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：價格不變下，原用 5.5 的工作流可小量對比後切換；Sonnet 5.6 的 Claude Code 成本與強制 thinking 可能影響既有用量與設定。

## 仍待確認

- 官方定價頁是否同步收錄 5.6：未驗證。
- 第三方獨立評測結果：未驗證（目前僅廠商自報）。
