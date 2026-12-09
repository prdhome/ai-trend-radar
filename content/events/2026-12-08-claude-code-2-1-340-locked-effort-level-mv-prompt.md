---
id: 2026-12-08-claude-code-2-1-340-locked-effort-level-mv-prompt
title: "Claude Code 2.1.340：managed settings 可鎖定 effort level、accept-edits 模式每次 mv 都詢問、自架 runner 破壞性變更"
event_at: "2026-12-08T00:00:00Z"
verified_at: "2026-12-09T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code releases（GitHub）"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.340"
    publisher: "Anthropic（GitHub）"
impact: monitor
summary: "Anthropic 於 2026-12-08 釋出 Claude Code 2.1.340：managed settings 新增 lockedEffortLevel，accept-edits 模式每次 mv 都會先詢問（headless 需 Bash(mv *) 允許規則），Team／Enterprise 登入過期時通常直接停止，自架 runner 改用 managed-settings.json 的雲端供應商與登入指令。"
impact_summary: "推論：用 headless 或 accept-edits 跑腳本、或管理自架 runner 的人，升級前應檢查 mv 規則與 managed-settings.json，以免流程中斷或帳單改記到雲端帳戶。"
next_check: "確認 2.1.341 之後是否調整 accept-edits 的 mv 詢問行為。"
next_check_at: "2026-12-16T10:00:00+08:00"
related_events:
  - 2026-12-07-claude-code-2-1-339-auto-mode-safety-check-ending-remote-control-prompt
---

## 已確認事實

- release 頁（v2.1.340，標示 08 Dec，頁面未顯示年份）：managed settings 新增 `lockedEffortLevel`，管理員可鎖定 effort level；Vertex AI 組織可在 `/login` 使用 Google 登入（由 Enterprise Admin Console 管理）。
- 行為變更：accept-edits 模式每次 `mv` 都先詢問，headless 執行需有 `Bash(mv *)` 之類的允許規則；macOS 15+ 的 computer use 可在背景運作；Team／Enterprise 登入過期時通常停止，而非退回已儲存的 Console 登入。
- 破壞性（自架 runner）：工作階段改用 `managed-settings.json` 中的雲端供應商與登入指令，費用記在該雲端帳戶；不想要者需在更新前刪除。
- 修正：Apple silicon 上 Intel Linux 容器當機、resume 被終止後訊息遺失、git 卡住、貼上文字遺失、2.1.339 造成外掛被停用的回歸等。
- 讀取方式：實際讀取 release 頁（WebFetch 摘要，僅讀到前約 100000／125399 字元）。

## 對我的影響（推論）

- 以下為推論：依賴 headless 的自動化可能因 mv 詢問而卡住；管理多台機器的團隊可用 lockedEffortLevel 統一設定。

## 仍待確認

- 頁面未顯示年份：依與 2.1.339（2026-12-07）的順序判斷，未驗證。
- release 頁後段（約 25000 字元）未讀到，可能有未列入的項目：未驗證。
