---
id: 2026-12-15-github-pull-request-artifacts-public-preview
title: "GitHub：Pull request artifacts 公開預覽"
event_at: "2026-12-15T00:00:00Z"
verified_at: "2026-12-16T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Pull request artifacts are now in public preview"
    url: "https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/"
    publisher: "GitHub"
impact: evaluate
summary: "GitHub 於 2026-12-15 推出 pull request Artifacts 分頁公開預覽，可附加 Markdown／HTML 證據並綁定特定 commit，agent 也可讀寫。"
impact_summary: "推論：可作為 agent 提交程式碼時附上測試與截圖證據的集中處，利於審查。"
---

## 已確認事實

- PR 新增 Artifacts 分頁，人、app 與 agent 可附加分析、示範與互動證據。
- Artifact 為 Markdown 或 HTML 檔；Markdown 可含圖片與影片，HTML 可互動；可連結到特定 commit。
- github.com 上對所有人公開預覽；於 Feature Preview 開啟「Pull Request Artifacts」。
- 發佈方式：REST `PUT /repos/{owner}/{repo}/pulls/{pr_number}/artifacts/{name}`、`gh-pr-artifact` 擴充、GitHub MCP Server 2.3.0+（啟用 `pull_request_artifacts`）、Actions／Agentic Workflows／Copilot automations。
- 已讀取該 changelog 文章全文。

## 對我的影響（推論）

- 以下為推論：agent 工作流程可考慮把測試輸出與截圖放進 artifacts。

## 仍待確認

- 正式 GA 時程與用量限制：未驗證（頁面未列）。
