---
id: 2026-12-14-claude-code-2-1-347-eval-builder-rm-guard-breaking-changes
title: "Claude Code 2.1.347：/eval-builder、rm 防護與多項破壞性變更"
event_at: "2026-12-14T00:00:00Z"
verified_at: "2026-12-15T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.347 release notes（GitHub Releases）"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.347"
    publisher: "Anthropic（GitHub）"
impact: action
summary: "Claude Code v2.1.347（12/14）新增 /eval-builder（beta）與對家目錄／整碟／系統頂層資料夾 rm 的拒絕檢查，並含 CLAUDE_CONFIG_DIR、TLS、xargs 規則等四項破壞性變更。"
impact_summary: "推論：使用 CLAUDE_CONFIG_DIR、自訂憑證、Bash allow 規則或 Agent SDK／GitHub Actions 的團隊升級前應先檢查相容性。"
next_check: "觀察後續 2.1.x 是否針對這些破壞性變更修補或調整。"
next_check_at: "2026-12-22T10:00:00+08:00"
related_events:
  - 2026-12-11-claude-code-2-1-346-sandbox-new-repos-otel-mcp-get-redact
---

## 已確認事實

- GitHub Releases 頁（v2.1.347，標示 14 Dec；頁面未顯示年份，頁尾為 2026）。
- 新增：`/eval-builder`（付費方案 beta），用過去 PR 測試 `/code-review`，看 `REVIEW.md` 修改是否有幫助；`/desktop` 與 `claude --desktop`（API key／Console 帳號）；透過裝置管理以 `inferenceIdpOidc` 與 `ANTHROPIC_BASE_URL` 做公司 SSO 登入。
- 安全：macOS／Linux／WSL 上拒絕對家目錄、整個磁碟或系統頂層資料夾執行 `rm`，腳本內也一樣（自架 runner 或暫時設定資料夾除外）。
- 破壞性變更（原文標 breaking）：
  - 設定 `CLAUDE_CONFIG_DIR` 時不再載入 `~/.claude` 的指示；
  - TLS 拒絕未標示為 CA 的受信任根／中介憑證；
  - `Bash(rm *)`、`Bash(sed *)` 等 allow 規則不再涵蓋經 `xargs` 執行的指令；
  - Agent SDK 與 Claude Code GitHub Actions 中含 shell 語法（如 `$`、括號）的唯讀 Bash 指令需權限或 allow 規則。
- 另有 Claude Code on the web 的 Owner 設定可關閉 Team／Enterprise 的個人雲端環境，以及大量錯誤修正。
- 已讀取該 release 頁全文。

## 對我的影響（推論）

- 以下為推論：CI 或自動化若依賴舊的 Bash allow 規則、`CLAUDE_CONFIG_DIR` 或非標準憑證，升級後可能出現權限提示或連線失敗，建議先在非關鍵環境試跑。

## 仍待確認

- 各破壞性變更對特定環境的實際影響：未驗證。
- `/eval-builder` 的實際效果與計費影響：未驗證。
