---
id: 2026-12-07-claude-code-2-1-339-auto-mode-safety-check-ending-remote-control-prompt
title: "Claude Code 2.1.339：auto mode 內建安全檢查將結束的警告、Remote Control 預設開啟前先詢問、Bedrock／Vertex／Foundry 加入 Haiku 5.5"
event_at: "2026-12-07T00:00:00Z"
verified_at: "2026-12-08T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.339 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.339"
    publisher: "Anthropic（GitHub）"
impact: monitor
summary: "Anthropic 於 2026-12-07 釋出 Claude Code 2.1.339：直連或經 gateway 且沒有伺服器端替代機制的工作階段會看到「auto mode 內建安全檢查即將結束」的警告，Remote Control 預設開啟前改為在終端機先詢問，Bedrock、Vertex、Foundry 的 /model 加入 Haiku 5.5，二進位檔改為預先編譯並有多項平台與自架 runner 的破壞性變更。"
impact_summary: "推論：使用 auto mode、自架 runner 或 Linux 受限環境（ulimit、overcommit 設定）的人，升級前應先讀 release notes 的 breaking changes，否則可能無法啟動或權限行為改變。"
next_check: "確認 auto mode 內建安全檢查結束的實際日期與替代做法（server-side replacement）。"
next_check_at: "2026-12-15T10:00:00+08:00"
related_events:
  - 2026-12-04-claude-code-2-1-337-plugin-install-git-skill-background
---

## 已確認事實

- release 頁（v2.1.339，標示 07 Dec 21:23，頁面未顯示年份與時區，標為 Latest）。
- Auto mode：新增「auto mode 內建安全檢查即將結束」的警告，對象是直連或經 gateway、且沒有伺服器端替代機制的工作階段；另新增一則關於「結束後會編輯工具輸入的 hooks」的警告。無法執行安全檢查時，更常改為詢問而非拒絕。
- Remote Control：預設開啟前改為在終端機先詢問；要在已被關閉處恢復，需移除設定檔中的 `disableRemoteControl: true`。Code Mode 新增 Remote Control、`/background`、`/fork`。
- 模型：Bedrock、Vertex、Foundry 的 `/model` 新增 Haiku 5.5。
- 破壞性或平台變更：二進位檔改為預先編譯，忽略 `BUN_INSPECT` 與多數 `BUN_OPTIONS`，Linux／macOS 堆疊限制需至少 540 KB；某些 `vm.overcommit_memory=2`、`ulimit -d` 低於 7 GB 或 Rosetta 設定下 Linux 可能無法啟動；自架 runner 的 `--trust-workspace false` 與 Kubernetes 唯讀掛載設定讀取方式改變；啟動時關於 managed settings 的問題預設改為「No, exit Claude Code」。
- 另有大量修正與 VS Code、Claude Code on the web 的改動（完整清單見 release 頁）。
- 讀取方式：實際讀取 release tag 頁全文（WebFetch）。

## 對我的影響（推論）

- 以下為推論：依賴 auto mode 自動核准的 CI 或長時間無人值守工作流，需關注安全檢查結束後的行為差異。
- 以下為推論：自架 runner 與 Kubernetes 部署者應在升級前檢查 breaking changes 清單。

## 仍待確認

- 安全檢查結束的日期與「伺服器端替代機制」的適用條件：release 頁未說明，未驗證。
- 頁面未顯示年份與時區，年份依與 2.1.337（2026-12-04）的版本順序判斷：未驗證。
- 2.1.338 未出現在所讀頁面中：未驗證其內容。
