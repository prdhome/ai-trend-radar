---
id: 2026-11-30-github-copilot-opus-4-8-fast-deprecated
title: "GitHub Copilot 於 2026-11-30 棄用 Claude Opus 4.8（fast）"
event_at: "2026-11-30T00:00:00Z"
verified_at: "2026-12-01T10:30:00+08:00"
category: pricing
vendors: [github, anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Opus 4.8 (fast) deprecated on November 30, 2026"
    url: "https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026"
    publisher: "GitHub Changelog"
impact: evaluate
summary: "GitHub 於 2026-11-30 公告：Claude Opus 4.8（fast）已在所有 Copilot 體驗棄用並移出模型選單，原因是 Anthropic 結束該模型的存取，建議改用最新的 Claude Opus 模型。"
impact_summary: "推論：仍指定 Opus 4.8 fast 的工作流程或整合會失效，需改用替代模型。"
next_check: "確認替代模型的計費倍率與 Enterprise 政策啟用情況。"
next_check_at: "2026-12-08T10:00:00+08:00"
related_events:
  - 2026-10-31-claude-code-opus-4-8-fast-mode-deprecated
  - 2026-11-16-github-copilot-models-deprecated-nov-16
---

## 已確認事實

- GitHub Changelog（2026-11-30）：Claude Opus 4.8（fast）已在所有 Copilot 體驗（Chat、inline edits、ask 與 agent 模式、程式碼補全）棄用，不再出現在模型選單。
- 原因：Anthropic 決定結束該模型的存取。建議替代：「最新的 Claude Opus 模型」。
- Enterprise 與 Business 在預設模型啟用下自動取得替代模型，除非管理員關閉全域預設或明確停用；全域預設關閉時，管理員可在 Copilot 設定的模型政策開啟。
- 移除棄用模型本身不需動作；使用者應把工作流程與整合改為受支援的模型。
- 讀取方式：經 WebFetch 摘要擷取該 changelog 頁，非逐字全文。

## 對我的影響（推論）

- 以下為推論：寫死 Opus 4.8 fast 的設定在此日後可能出錯，應改用替代模型並確認計費倍率。

## 仍待確認

- 「最新的 Claude Opus 模型」具體指哪一版、計費倍率是否相同：摘要未載明，未驗證。
