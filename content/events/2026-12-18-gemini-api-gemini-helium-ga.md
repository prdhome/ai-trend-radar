---
id: 2026-12-18-gemini-api-gemini-helium-ga
title: "Gemini API：gemini-helium 正式 GA（1M context、五段 thinking、影片 auto 處理）"
event_at: "2026-12-18T00:00:00Z"
verified_at: "2026-12-21T10:30:00+08:00"
category: model
vendors: [google]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Gemini API changelog（Google AI Studio 文件）"
    url: "https://aistudio.google.com/docs/changelog"
    publisher: "Google"
impact: evaluate
summary: "Google 於 2026-12-18 讓 gemini-helium 在 Gemini API 與 AI Studio GA（免費與付費層），1M token context、五段 thinking，並新增影片 auto 處理模式。"
impact_summary: "推論：用 Gemini API 的團隊可評估由 gemini-4-hydrogen 升級；PDF 預設改以頁面圖片處理，可能改變 token 用量與成本。"
related_events:
  - 2026-12-18-github-copilot-gemini-helium-ga
next_check: "確認 gemini-helium 官方單價（pricing 頁）與 gemini-4-hydrogen 是否有停用時程"
next_check_at: "2027-01-08T10:00:00+08:00"
---

## 已確認事實

- Gemini API changelog（December 18, 2026）：`gemini-helium` GA，免費與付費層皆可用，經 Interactions API 與 `generateContent`；頁面稱其接續 `gemini-4-hydrogen`。
- 規格：統一 1M token context window，單次請求預設 64K；thinking 分五段（`minimal`、`low`、`medium`、`high`（預設）、`xhigh`）。
- PDF：預設以 `page_image` 處理；`content_layers` 設 `["page_image","page_text"]` 會加上擷取文字，僅設 `["page_text"]` 則不含頁面圖片；明確要求 `page_text` 會計入擷取文字 token。
- 影片：新增 `"auto"` 處理模式（`media_processing="AUTO"`），由伺服器依長度選擇靜態或 agentic 處理；支援的 SDK 版本在 gemini-helium 預設為 `auto`，較早的 agentic 模型可手動啟用。
- 該段落未列價格、速率限制數字，也未列任何停用或下線。
- 讀取方式：實際讀取該 changelog 頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：從 gemini-4-hydrogen 升級時，PDF 預設改成頁面圖片，token 用量與帳單可能與以往不同，上線前宜先小量對比。

## 仍待確認

- 單價與速率限制：未驗證（changelog 該段未列，需讀 pricing 頁）。
- gemini-4-hydrogen 是否有停用時程：未驗證。
