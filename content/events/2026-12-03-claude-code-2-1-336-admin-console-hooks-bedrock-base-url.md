---
id: 2026-12-03-claude-code-2-1-336-admin-console-hooks-bedrock-base-url
title: "Claude Code 2.1.336：Admin Console 託管 hooks／狀態列、Bedrock 等 base URL、allowedAdminConsoleOrgUUIDs"
event_at: "2026-12-03T00:00:00Z"
verified_at: "2026-12-04T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.336 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.336"
    publisher: "Anthropic（GitHub）"
impact: monitor
summary: "Anthropic 於 2026-12-03 釋出 Claude Code 2.1.336：Enterprise Admin Console 的託管設定可套用 hooks 與狀態列，新增 Bedrock／Mantle／Google Cloud Agent Platform／Microsoft Foundry 的 base URL 支援與 allowedAdminConsoleOrgUUIDs 設定，並改動狀態列 used_percentage 計算方式。"
impact_summary: "推論：管理 Enterprise 組織或自訂狀態列腳本的人，升級前要確認 used_percentage 改以 auto-compact 視窗計算是否影響既有腳本。"
next_check: "確認 2.1.336 之後的版本是否再調整託管設定或狀態列欄位語意。"
next_check_at: "2026-12-11T10:00:00+08:00"
related_events:
  - 2026-12-03-claude-code-2-1-335-mcp-add-web-interrupt-hook
---

## 已確認事實

- release 頁（v2.1.336，標示 03 Dec 20:16，頁面未顯示年份與時區）：Enterprise Admin Console 組織的託管設定可套用 hooks 與狀態列；新增 Amazon Bedrock、Mantle、Google Cloud Agent Platform、Microsoft Foundry 連線的 base URL 支援；新增 Bedrock proxy 的身分提供者登入；AWS GovCloud Bedrock 在未設 base URL 時改用 FIPS endpoint。
- 新增 `allowedAdminConsoleOrgUUIDs` 託管設定：登入後套用組織設定，與 `forceLoginOrgUUID` 不同的是仍允許 API key 與 token。
- 變更：狀態列的 `used_percentage`／`remaining_percentage` 改為對 auto-compact 視窗計算（與 `/context` 一致）；要看完整視窗請用 `total_input_tokens / context_window_size`。`/model` 不再列出已退役模型（使用中的除外）；auto mode 會審查更多 Bash／PowerShell 指令。
- 新增環境變數 `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`、`CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS`；`claude plugin validate` 對 `bin/` 內檔案發警告（claude.ai 會拒絕）；Remote Control 可回應 in-process teammate 的權限提示。另有大量修正。
- 讀取方式：實際讀取 release tag 頁全文（WebFetch）。

## 對我的影響（推論）

- 以下為推論：依賴狀態列百分比做提醒或自動化的腳本，數值語意改變，升級後可能與過去不可比。
- 以下為推論：使用 Bedrock／Foundry 等閘道的組織可評估改用 base URL 設定。

## 仍待確認

- 頁面未顯示年份與時區，年份依與 2.1.335（2026-12-03）的版本順序判斷：未驗證。
- 各項功能是否限特定方案或逐步推出：未驗證。
