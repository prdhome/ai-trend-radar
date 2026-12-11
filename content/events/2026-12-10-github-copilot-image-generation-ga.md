---
id: 2026-12-10-github-copilot-image-generation-ga
title: "GitHub Copilot：圖像生成正式發布（GPT Image 2.5 Flare，計入 AI credits）"
event_at: "2026-12-10T00:00:00Z"
verified_at: "2026-12-11T10:30:00+08:00"
category: agent
vendors: [github, openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Image generation in GitHub Copilot is generally available（GitHub Changelog）"
    url: "https://blog.github.com/changelog/2026-12-10-image-generation-in-copilot-ga/"
    publisher: "GitHub"
impact: evaluate
summary: "GitHub 於 2026-12-10 宣布 Copilot 圖像生成正式發布：可在 VS Code、Copilot app、Copilot CLI 與 github.com 雲端中生成並編輯圖片，使用 GPT Image 2.5 Flare，單獨計費並計入 AI credits。"
impact_summary: "推論：需要在專案內快速產出圖像素材的人可試用，但費用以 AI credits 計且與對話模型分開，大量使用前需先看額度。"
related_events:
  - 2026-12-02-github-copilot-ai-usage-api-per-model-tokens
next_check: "確認圖像生成的 AI credits 單價與組織管理設定"
next_check_at: "2026-12-18T10:00:00+08:00"
---

## 已確認事實

- GitHub Changelog（December 10, 2026）：在 Copilot chat 描述圖片即可生成檔案；Copilot 在對話中預覽、存入專案，並可在同一對話要求修改。
- 頁面稱使用 GPT Image 2.5 Flare；可選擇加上可見的「Made with AI」浮水印。
- 方案：Copilot Pro、Pro+、Business、Enterprise（頁面未提 Free）。
- 可用位置：Visual Studio Code、GitHub Copilot app、Copilot CLI、github.com 上的 Copilot 雲端。
- 計費：與該 session 的模型分開計費，計入 AI credits；頁面未提 premium requests 或具體用量上限。
- 讀取方式：實際讀取該文章頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：圖像費用獨立於對話模型，預算追蹤時需另列。

## 仍待確認

- 每張圖的 AI credits 單價與上限：頁面未提，未驗證。
- Free 方案是否可用：未驗證。
