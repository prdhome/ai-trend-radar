---
id: 2026-12-10-github-copilot-programmatic-tool-calling-preview
title: "GitHub Copilot：programmatic tool calling 公開預覽（模型寫 JavaScript 程式串接工具呼叫）"
event_at: "2026-12-10T00:00:00Z"
verified_at: "2026-12-11T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Programmatic tool calling in GitHub Copilot（GitHub Changelog）"
    url: "https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/"
    publisher: "GitHub"
impact: evaluate
summary: "GitHub 於 2026-12-10 推出 Copilot programmatic tool calling 公開預覽（預設關閉）：模型可寫短 JavaScript 程式，經 run_program 工具在受限環境執行，串接多個工具呼叫以減少往返與 token。"
impact_summary: "推論：多步驟、需處理大量工具輸出的任務可能更省 token，但為預覽且預設關閉，上線前需自行測試；組織帳號受 Copilot 政策管控。"
related_events:
  - 2026-12-03-github-copilot-code-review-dependency-license-scans-preview
next_check: "確認此功能何時 GA，以及計費（token／AI credits）如何計算"
next_check_at: "2026-12-25T10:00:00+08:00"
---

## 已確認事實

- GitHub Changelog（December 10, 2026）：選用功能，讓模型寫短 JavaScript 程式，由 Copilot 透過 `run_program` 工具執行；程式可串接相依的工具呼叫、迴圈處理項目、過濾大型輸出並只回傳最終結果。
- 安全說明（官方）：程式在 Copilot runtime 內建的受限 JavaScript 環境本機執行，除 Copilot 既有工具外無法直接存取檔案系統、網路或 shell；既有權限提示、hooks 與 sandbox 設定仍適用。
- 狀態：公開預覽、預設關閉；適用所有 Copilot 方案，Business／Enterprise 依組織政策。
- 啟用：Copilot CLI（v1.0.123+）`/settings programmaticToolCalling on`；Copilot app（v1.7.0+）Settings → Experimental；VS Code（v1.150.0+）`chat.copilot.programmaticToolCalling.enabled`；Copilot SDK（v2.0.11+）session 選項 `tools.programmaticToolCalling.enabled`。
- 讀取方式：實際讀取該文章頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：減少模型往返可能降低延遲與 token 用量，實際節省幅度官方未提供。

## 仍待確認

- 實際節省 token 的幅度與計費方式：未驗證。
- GA 時程：未驗證。
