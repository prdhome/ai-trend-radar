---
id: 2026-12-15-claude-code-2-1-348-code-review-hides-nits-memory-md
title: "Claude Code 2.1.348：/code-review 預設隱藏次要發現、MEMORY.md 不再是嚴格指令"
event_at: "2026-12-15T20:07:00Z"
verified_at: "2026-12-16T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.348 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.348"
    publisher: "GitHub（anthropics/claude-code）"
impact: evaluate
summary: "Claude Code 2.1.348 於 2026-12-15 釋出，/code-review 在 Opus 5.5／Fable 且低於 max 時改為隱藏次要發現，MEMORY.md 不再被當成必須嚴格遵守的指令。"
impact_summary: "推論：依賴 /code-review 完整輸出或把硬規則放在 MEMORY.md 的流程需調整（規則改放 CLAUDE.md）。"
related_events:
  - 2026-12-14-claude-code-2-1-347-eval-builder-rm-guard-breaking-changes
---

## 已確認事實

- release 頁顯示 v2.1.348 發佈於 15 Dec 20:07（頁面未顯示年份，與 2.1.347 後續版號相符）。
- Changed：`/code-review` 在終端機與雲端、Opus 5.5 與 Fable 低於 max effort 時改為找漏掉的 bug 並隱藏次要發現；`--include-nits`／`--include-pre-existing` 可顯示。
- Changed：auto memory 的 `MEMORY.md` 不再以「必須完全遵守的指令」呈現給 Claude；嚴格規則請放 `CLAUDE.md`。
- Changed：VS Code 與 `claude -p` 在 Claude 方案對話改用 Console API key 前會停止；需用 `/fork`、`--fork-session` 或 `--allow-account-switch`。
- Changed：Artifact 工具可發佈的頁面／檔案上限提高到 23 MiB。
- Fixed：修復 2.1.347 的多項回歸（gateway 403 beta header、HTTP MCP 工具遺失、auto mode 重複送出 400/422 等）。
- Self-hosted runner 有數項標示 breaking 的 git 讀取與 `--nested-model-access` 行為變更。
- 已讀取該 release 頁全文。

## 對我的影響（推論）

- 以下為推論：使用 CLAUDE.md 之外的位置放硬性規則者，升級後行為可能改變；依賴 code-review 全量輸出的流程要加旗標。

## 仍待確認

- 各項回歸修復是否在實際環境解決：未驗證。
- 年份由頁面推得（頁面未顯示）：未驗證。
