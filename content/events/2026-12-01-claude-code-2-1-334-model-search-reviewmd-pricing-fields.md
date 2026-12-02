---
id: 2026-12-01-claude-code-2-1-334-model-search-reviewmd-pricing-fields
title: "Claude Code 2.1.334：/model 搜尋、資料夾層級 REVIEW.md、modelPricing 新增快取寫入欄位"
event_at: "2026-12-01T00:00:00Z"
verified_at: "2026-12-02T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.334 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.334"
    publisher: "Anthropic（GitHub）"
impact: monitor
summary: "Anthropic 於 2026-12-01 釋出 Claude Code 2.1.334：/model 清單超過 25 個時提供搜尋、/code-review 支援資料夾層級 REVIEW.md、modelPricing 新增 cacheWrite5m／cacheWrite1h／longPrompt 欄位，另含大量修正。"
impact_summary: "推論：自訂 modelPricing 或 gateway pricing.overrides 的團隊可改用新欄位；其餘多為修正，升級風險低。"
next_check: "確認 2.1.334 之後的版本是否再調整 auto-compact 預設或 Grep ignore 行為。"
next_check_at: "2026-12-09T10:00:00+08:00"
related_events:
  - 2026-11-30-claude-code-2-1-333-review-md-agent-stop
---

## 已確認事實

- release 頁（v2.1.334，標示 01 Dec 22:12，頁面未顯示年份）新增：`/model` 清單超過 25 個模型時出現搜尋框；`/config` 新增 Auto-compact window 列；Windows Arm 支援 `/desktop`；`claude gateway --config <file> --check config` 可在不啟動下驗證設定檔。
- `/code-review` 本地審查現在也會遵循提交變更上層資料夾中的 REVIEW.md。
- `modelPricing` 新增 `cacheWrite5m`、`cacheWrite1h`，Haiku 5.5 另有 `longPrompt`；gateway `pricing.overrides` 新增對應的 `cache_write_5m`、`cache_write_1h`、`long_prompt`，舊鍵仍可用。
- 行為變更：auto-compact 的各模型自動設定在多數目前 1M 模型上改為接近 400K（逐步推出）；Grep 套用較少的 ignore 檔，可能顯示過去被隱藏的檔案；受管理的 `PostToolUse` hook 在工具無法使用改寫時會回傳錯誤。
- 另有大量修正（worktree 起始分支、Code Mode、MCP 高 CPU、plugin 載入等）。
- 讀取方式：實際讀取 release tag 頁（WebFetch 摘要，列出完整變更清單）。

## 對我的影響（推論）

- 以下為推論：自訂成本追蹤的人可改用新的快取寫入欄位以更貼近官方計價。
- 以下為推論：auto-compact 預設改變可能讓長 session 的壓縮時機不同，需觀察。

## 仍待確認

- 頁面未顯示年份，年份依與 2.1.333（2026-11-30）的版本順序判斷：未驗證。
- auto-compact 變更的實際推出範圍：未驗證。
