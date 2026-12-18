---
id: 2026-12-17-claude-code-2-1-352-code-review-stack-mcp-param-rules
title: "Claude Code 2.1.352：/code-review --stack、MCP 參數級權限規則、2027-01-05 起 proxy 路徑變更"
event_at: "2026-12-17T18:35:00Z"
verified_at: "2026-12-18T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.352 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.352"
    publisher: "GitHub（anthropics/claude-code）"
impact: evaluate
summary: "Claude Code 2.1.352 於 2026-12-17 釋出：新增 /code-review --stack、可針對 MCP 工具單一參數設 deny/ask 規則，並預告 2027-01-05 起付費訂閱在 proxy／自訂 CA 後的請求會走 /v1/messages 路徑前綴。"
impact_summary: "推論：在公司 proxy 或自訂 CA 後使用 Claude Code 的團隊，需在 2027-01-05 前確認 proxy 規則涵蓋 /v1/messages 前綴。"
related_events:
  - 2026-12-16-claude-code-2-1-349-mcp-events-subagents-64
next_check: "確認 2027-01-05 proxy 路徑變更是否如期生效，以及官方文件是否補充說明"
next_check_at: "2027-01-05T10:00:00+08:00"
---

## 已確認事實

- release 頁顯示 v2.1.352 發佈於 17 Dec 18:35（頁面未顯示年份）；2.1.350、2.1.351（16 Dec）僅標示一般錯誤修正。
- 新增 `/code-review --stack`：一次審查分支與其堆疊的上游分支，結果依分支分組；搭配 `--comment` 時各 finding 發到對應分支的 PR。
- 權限：deny／ask 規則可針對 MCP 工具的單一參數，例如 `mcp__github__create_pull_request(repo:acme*)`；macOS 新增 `sandbox.network.allowLocalPorts`；新增 `pluginRedirects` managed setting，讓組織把使用者導向已審核的 plugin 副本。
- `/fast` 可在 Google Cloud 上的 Claude Models（Anthropic 託管，Claude Desktop 除外）用於 Opus 5.5 與最新 Fable，被拒時退回標準速度。
- 需注意：使用自訂憑證／TLS 設定的 Pro、Max、Ultra 工作階段，部分請求可能改走 `/v1/messages/` 下的路徑；**自 2027-01-05 起所有付費訂閱在 proxy 或自訂 CA 後都會如此**，需更新 proxy 規則以符合 `/v1/messages` 前綴。
- 其他變更：移除實驗性 XAA MCP 登入；Artifact 工具發佈上限由 23 MiB 增至 32 MiB；auto mode 會封鎖被安全檢查標記的遞迴刪除；自架 runner 的 log 文字有破壞性變更、`EnterWorktree` 拒絕子模組。
- 讀取方式：實際讀取該 release 頁（WebFetch 摘要，頁面長，完整清單以官方頁為準）。

## 對我的影響（推論）

- 以下為推論：若公司網路以路徑白名單管控 Claude 流量，需在 2027-01-05 前調整，否則可能連線失敗。
- 以下為推論：stacked PR 工作流可評估 `--stack`。

## 仍待確認

- 路徑變更對各方案（Team／Enterprise／API）的實際範圍：未驗證，頁面僅寫「所有付費訂閱」。
