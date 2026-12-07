---
id: 2026-12-04-github-copilot-usage-metrics-api-user-pull-request-activity
title: "GitHub Copilot usage metrics API：使用者層級報告新增 pull request 活動欄位"
event_at: "2026-12-04T00:00:00Z"
verified_at: "2026-12-07T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Copilot usage metrics API adds pull request activity to user reports"
    url: "https://blog.github.com/changelog/2026-12-04-copilot-usage-metrics-api-adds-pull-request-activity-to-user-reports/"
    publisher: "GitHub Changelog"
impact: evaluate
summary: "GitHub 於 2026-12-04 在 Copilot usage metrics API 的使用者層級 1 日與 28 日報告新增 pull_requests 物件，含建立、審查、合併數，並區分 Copilot cloud agent 建立與 Copilot code review 審查的部分。"
impact_summary: "推論：管理員可在使用者層級量化 Copilot cloud agent 與 code review 對 PR 流程的參與度；注意使用者加總可能低於組織總數。"
related_events:
  - 2026-12-02-github-copilot-ai-usage-api-per-model-tokens
---

## 已確認事實

- GitHub Changelog（日期 2026-12-04）：Copilot usage metrics API 的使用者層級 1 日與 28 日報告，每列新增 `pull_requests` 物件。
- 欄位：`total_created`（含 Copilot cloud agent 代建）、`total_created_by_copilot`、`total_reviewed`（不含自己的 PR）、`total_reviewed_by_copilot`、`total_merged`、`total_merged_created_by_copilot`、`total_merged_reviewed_by_copilot`。
- 適用企業與組織；企業擁有者、帳務管理者、組織擁有者及具「View Organization/Enterprise Copilot Metrics」權限的自訂角色可檢視；需啟用 Copilot usage metrics policy。
- 注意事項：使用者僅在當天有使用 Copilot 時出現；Copilot cloud agent 以外的 bot PR 不歸屬使用者，故使用者加總可能低於組織／企業總數；一個 PR 有兩位審查者時各計一次；合併中位時間不在使用者報告內。
- 讀取方式：經 blog.github.com 實際讀取該 changelog 頁全文（來源 URL 採實際讀到的 blog.github.com 路徑；github.com 同路徑回 404）。

## 對我的影響（推論）

- 以下為推論：想評估 Copilot cloud agent 或 code review 實際使用量的團隊，可用這些欄位做使用者層級追蹤。
- 以下為推論：欄位屬使用量指標，是否代表生產力提升需另行判斷。

## 仍待確認

- 是否之後擴及其他報告層級或加入合併時間：頁面未說明，未驗證。
