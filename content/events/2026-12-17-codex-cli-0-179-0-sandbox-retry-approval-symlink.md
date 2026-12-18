---
id: 2026-12-17-codex-cli-0-179-0-sandbox-retry-approval-symlink
title: "Codex CLI 0.179.0：沙箱外重試需另行核准、唯讀限制涵蓋 symlink、TUI 改進"
event_at: "2026-12-17T00:00:00Z"
verified_at: "2026-12-18T10:30:00+08:00"
category: agent
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Codex rust-v0.179.0 release"
    url: "https://github.com/openai/codex/releases/tag/rust-v0.179.0"
    publisher: "GitHub（openai/codex）"
impact: monitor
summary: "Codex CLI 0.179.0 於 2026-12-17 釋出穩定版：沙箱指令被重試到沙箱外時需另行核准、唯讀沙箱限制套用到經 symlink 存取的目錄，並加入 TUI 與 MCP 改進。"
impact_summary: "推論：依賴自動重試跳出沙箱的流程，升級後可能多出核准提示。"
related_events:
  - 2026-12-15-codex-cli-0-178-0-gpt-6-3-astra-default-goal-persistent
next_check: "確認 0.180.0 穩定版內容"
next_check_at: "2026-12-24T10:00:00+08:00"
---

## 已確認事實

- release 頁標示 0.179.0 為 17 Dec 的 Latest 穩定版（頁面未顯示年份，推定為 2026）。
- 安全：重試沙箱指令到沙箱外現在需要另行核准；唯讀限制在經 symlink 存取目錄時仍生效。
- TUI：Ctrl+X 後按 o 隱藏兩側邊欄、Vim 風格動作複製 transcript、可釘選 Cloud 任務、可從側邊欄開啟檔案。
- MCP：`/mcp login` 可自動補全伺服器名稱；HTTP 啟動暫時失敗後，工具會在之後回合恢復。
- 其他：Linux ARM64 內含靜態 ripgrep、降低啟動負擔並重用 HTTP 連線；Cloud 重連不再出現重複或不完整回覆。
- 讀取方式：實際讀取 release 頁與 tag 頁（WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：重視沙箱邊界的團隊可受益於更嚴格的核准；自動化腳本可能因多出提示而中斷。

## 仍待確認

- 0.180.0 預發行版內容：頁面無說明，未驗證。
