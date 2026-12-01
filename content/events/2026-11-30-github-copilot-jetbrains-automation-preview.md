---
id: 2026-11-30-github-copilot-jetbrains-automation-preview
title: "GitHub Copilot for JetBrains：Automation（預覽）、Foundry／Azure OpenAI 模型、JetBrains MCP 整合 GA"
event_at: "2026-11-30T00:00:00Z"
verified_at: "2026-12-01T10:30:00+08:00"
category: agent
vendors: [github, microsoft]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Automation and more in GitHub Copilot for JetBrains"
    url: "https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains"
    publisher: "GitHub Changelog"
impact: monitor
summary: "GitHub 於 2026-11-30 更新 Copilot for JetBrains：新增可排程的 Automation（預覽）、可設定 Microsoft Foundry／Azure OpenAI 模型與思考強度，內建 JetBrains MCP server 整合在 IDE 2026.1 以上 GA，並終止支援 2025.2。"
impact_summary: "推論：使用 JetBrains 2025.2 的團隊需升級到 2025.3 以上才能持續收到 Copilot 更新。"
next_check: "確認 Automation 何時 GA、各方案可用性與計費。"
next_check_at: "2026-12-15T10:00:00+08:00"
related_events:
  - 2026-11-03-github-copilot-jetbrains-air
---

## 已確認事實

- GitHub Changelog（2026-11-30，Release）：Copilot for JetBrains 新增 Automation（Preview，可建立自動化任務並定期執行）、可設定 Microsoft Foundry 與 Azure OpenAI 模型並選擇思考強度（custom agent 自動使用偏好清單中第一個可用模型）、從 Copilot app 的 session 直接在 IntelliJ IDEA 中接續。
- 內建 JetBrains MCP server 整合在 JetBrains IDE 2026.1 以上 GA。Maven 弱點檢查恢復把相依座標送往 GitHub Advisory Database。
- JetBrains IDE 2025.2 的支援已終止，需升級到 2025.3 以上才能持續收到 Copilot 更新。
- 另有 UI 與穩定性改進（inline chat 顯示模型與 token 資訊、設定頁分組，並修正可能刪除聊天歷史、大型 session 恢復卡住、HTTPS proxy 後無法登入等問題）。
- 頁面未指明方案需求。讀取方式：經 WebFetch 摘要擷取，非逐字全文。

## 對我的影響（推論）

- 以下為推論：Automation 為預覽功能，排程任務涉及自動執行，導入前宜先在受控專案試用並確認權限。
- 以下為推論：需 Foundry／Azure OpenAI 的組織可評估改由 JetBrains 內直接設定。

## 仍待確認

- Automation 的方案資格、計費與權限模型：頁面未載明，未驗證。
