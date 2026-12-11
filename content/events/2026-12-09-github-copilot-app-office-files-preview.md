---
id: 2026-12-09-github-copilot-app-office-files-preview
title: "GitHub Copilot app：可建立與編輯 Word、Excel、PowerPoint 檔（公開預覽，需 Microsoft 帳號）"
event_at: "2026-12-09T00:00:00Z"
verified_at: "2026-12-11T10:30:00+08:00"
category: agent
vendors: [github, microsoft]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Work with Word, Excel, and PowerPoint files in the GitHub Copilot app（GitHub Changelog）"
    url: "https://blog.github.com/changelog/2026-12-09-create-and-edit-word-excel-and-powerpoint-files-in-the-github-copilot-app/"
    publisher: "GitHub"
impact: monitor
summary: "GitHub 於 2026-12-09 宣布 Copilot app 公開預覽：可要求 Copilot 建立 Office 檔或提供 OneDrive／SharePoint 連結，在對話旁的畫布編輯並多人即時協作；個人版預設開啟，Business／Enterprise 預設關閉。"
impact_summary: "推論：把 Copilot app 從寫程式延伸到文件作業；組織管理員需決定是否開放，並留意 Microsoft 365 權限與資料範圍。"
related_events:
  - 2026-12-10-github-copilot-programmatic-tool-calling-preview
next_check: "確認預覽期間 Business／Enterprise 的政策設定與正式發布時程"
next_check_at: "2026-12-25T10:00:00+08:00"
---

## 已確認事實

- GitHub Changelog（December 9, 2026）：可在 Copilot app 內建立並處理 Word、Excel、PowerPoint 檔；可要求 Copilot 建檔，或給 OneDrive／SharePoint 既有檔案連結；檔案在對話旁的畫布開啟，可自行編輯或請 Copilot 修改，多人可即時協作。
- 狀態：公開預覽。個人版預設啟用；Business、Enterprise 預覽期間預設停用，管理員可用 Copilot 政策控制。
- 需求：在 app 登入 Microsoft 帳號；畫布互動使用 Microsoft 365 帳號，檔案存取依 Microsoft 365 權限；新檔存於 OneDrive。頁面稱有 Microsoft 365 Copilot 授權者可要求 Copilot 直接建檔或修改，未說明其他使用者在畫布中能做什麼。
- 讀取方式：實際讀取該文章頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：資料會經 Microsoft 365，企業導入前需確認合規與權限。

## 仍待確認

- 無 Microsoft 365 Copilot 授權者的實際可用範圍：未驗證。
- GA 時程：未驗證。
