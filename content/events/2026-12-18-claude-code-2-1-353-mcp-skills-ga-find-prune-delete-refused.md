---
id: 2026-12-18-claude-code-2-1-353-mcp-skills-ga-find-prune-delete-refused
title: "Claude Code 2.1.353：MCP skills 正式推出、拒絕 find -prune -delete 組合、hooks 停用設定改為覆寫專案"
event_at: "2026-12-18T20:34:00+08:00"
verified_at: "2026-12-19T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.353 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.353"
    publisher: "GitHub (anthropics/claude-code)"
impact: evaluate
summary: "Claude Code v2.1.353（12/18）讓 MCP server 提供的 skills 正式推出，並拒絕同時用 -prune 與 -delete 的 find 指令、修正 2.1.352 的 macOS sandbox 回歸。"
impact_summary: "推論：使用 MCP skills 或 sandbox 的團隊可升級；disableAllHooks 的優先順序改變需確認既有設定。"
related_events:
  - 2026-12-17-claude-code-2-1-352-code-review-stack-mcp-param-rules
---

## 已確認事實

- GitHub release 頁顯示 v2.1.353 於 12/18 20:34 發布（頁面未標年份與時區；此處依頁面推定為 2026，時區未驗證）。
- 新增／變更：來自 MCP server 的 skills 正式推出（GA）；`claude -p --output-format json` 加入 `earlier_results`；新增 Claude Opus 4.1 的退役警告（Bedrock 上於 2027-01-08 退役）。
- 修正：無效的 managed `sandbox` 值導致 macOS 上所有網站被擋（2.1.352 的回歸）；同時使用 `-prune` 與 `-delete` 的 `find` 指令會刪除被 prune 資料夾內檔案，現在改為拒絕執行。
- 行為變更：`disableAllHooks` 等使用者設定現在覆寫專案設定（不含 `settings.local.json`）；auto mode 會讓 Claude 看到 `permissions.deny` 與 `autoMode` 規則。
- Claude Code on the web：setup script 支援 `with-network-secrets`；DSA 與原始 Diffie-Hellman 伺服器連線將於 2027-01-04 停用。
- 讀取方式：實際讀取該 release tag 頁（WebFetch 摘要；原文約 140 條，僅整理重點，非逐條核對）。

## 對我的影響（推論）

- 以下為推論：`find -prune -delete` 被拒可減少誤刪風險；若有自動化腳本用此組合，需改寫。
- 以下為推論：hooks 停用設定的優先權變動，可能改變專案內 hooks 是否執行，建議檢查。

## 仍待確認

- 完整 140 條變更中其他影響：未驗證。
- 發布時間的時區：未驗證。
