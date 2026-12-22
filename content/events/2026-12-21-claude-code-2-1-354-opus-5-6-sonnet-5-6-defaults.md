---
id: 2026-12-21-claude-code-2-1-354-opus-5-6-sonnet-5-6-defaults
title: "Claude Code 2.1.354：Opus 5.6／Sonnet 5.6 成為預設，effort 預設改 medium"
event_at: "2026-12-21T00:00:00Z"
verified_at: "2026-12-22T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.354 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.354"
    publisher: "GitHub (anthropics/claude-code)"
impact: action
summary: "Claude Code v2.1.354（12/21）把 Opus 5.6／Sonnet 5.6 設為多數方案與供應商的預設，effort 起始為 medium，並有多項雲端與自訂設定的重要變更。"
impact_summary: "推論：Bedrock／Vertex／Foundry 用戶若未明確指定模型可能遇到配額錯誤；想留在 5.5 需手動指定。"
related_events:
  - 2026-12-21-anthropic-claude-opus-5-6-sonnet-5-6-release
  - 2026-12-18-claude-code-2-1-353-mcp-skills-ga-find-prune-delete-refused
---

## 已確認事實

- Release 頁顯示 v2.1.354 於 12/21 發布（頁面未標年份；依頁面與公告推定為 2026）。
- 預設模型改為 `claude-opus-5-6`（$4/$20、1M context）與 `claude-sonnet-5-6`（$2/$10、1M context）；5.6 的 effort 預設 medium，5.5 儲存的 effort 與 auto-compact 設定不沿用。Enterprise 的 5.6 需管理員啟用。
- 想留在 5.5：`/model claude-opus-5-5` 或設定 `ANTHROPIC_DEFAULT_OPUS_MODEL`；Sonnet 5.6 在 `CLAUDE_CODE_EXTRA_BODY` 將 thinking 設為 disabled／between_tools 時會報錯。
- Bedrock／Vertex／Foundry 若配額不足可能失敗或卡住，建議明確設定兩個預設模型環境變數。
- 新功能：Shift+Up/Down 調 effort、`sandbox.filesystem.ask`、連接器檔案傳輸（Team／Enterprise 需啟用）、`MEMORY.md` 超過 200 行或 25KB 的警告、Code Review 每 repo 月費上限。`/usage` 總量下降，因先前重複計算 2–3 倍。
- 讀取方式：實際讀取該 release tag 頁（WebFetch 摘要，非逐條核對）。

## 對我的影響（推論）

- 以下為推論：升級後預設模型與 effort 都會變，成本與行為需重新觀察；雲端供應商用戶應先明確指定模型。

## 仍待確認

- 完整 release notes 逐條內容：未驗證（僅整理重點）。
