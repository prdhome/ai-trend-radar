---
id: 2026-12-15-codex-cli-0-178-0-gpt-6-3-astra-default-goal-persistent
title: "Codex CLI 0.178.0：新對話預設 GPT-6.3 Astra、新增 /goal 與 /persistent"
event_at: "2026-12-15T22:13:00Z"
verified_at: "2026-12-16T10:30:00+08:00"
category: agent
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Codex Release 0.178.0（rust-v0.178.0）"
    url: "https://github.com/openai/codex/releases/tag/rust-v0.178.0"
    publisher: "GitHub（openai/codex）"
impact: evaluate
summary: "Codex CLI 0.178.0 於 15 Dec 釋出：符合資格帳號的新對話預設使用 GPT-6.3 Astra，並新增 /goal、/persistent 與 /status 月度花費警示。"
impact_summary: "推論：未指定模型的 Codex 使用者會自動改用 GPT-6.3 Astra，成本與行為可能改變；/status 的花費警示有助控管。"
related_events:
  - 2026-12-11-codex-cli-0-177-3-gpt-6-3-astra-default-bedrock-vertex
---

## 已確認事實

- release 頁標示 0.178.0 為 Latest，發佈於 15 Dec（頁面未顯示年份）。
- 新對話在符合資格的消費者與商業帳號且未設定模型時，預設使用 GPT-6.3 Astra；可切換而不改動儲存的預設值。
- 新增 `/goal` 指令、`/persistent` 切換，以及在支援的對話以 Tab 引導目前回合。
- Windows 可透過實驗性 `/agents` 開啟 Cloud 對話；`/statusline` 可選自訂 MCP footer。
- `/status` 顯示支援供應商的月度花費，並在 70% 與 85% 額度時警示。
- `codex exec --json` 回報更多工具呼叫、hook 提示與 subagent 活動。
- 修正：切換／續接／fork 對話時保留權限與工作區資料夾；沙箱工作區 metadata 維持唯讀等。
- 已讀取該 release 頁（頁面摘要，未逐條讀完約 190 筆 changelog）。

## 對我的影響（推論）

- 以下為推論：以預設模型跑 Codex 的團隊應確認 GPT-6.3 Astra 的用量與費用是否符合預期。

## 仍待確認

- 「符合資格帳號」的確切範圍：未驗證。
- /goal 與 /persistent 的實際行為細節：未驗證。
