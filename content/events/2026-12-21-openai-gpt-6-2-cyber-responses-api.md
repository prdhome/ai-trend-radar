---
id: 2026-12-21-openai-gpt-6-2-cyber-responses-api
title: "OpenAI：GPT-6.2 Cyber 上線 Responses API（需 Daybreak Red 核准）"
event_at: "2026-12-21T00:00:00Z"
verified_at: "2026-12-22T10:30:00+08:00"
category: model
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "OpenAI API changelog"
    url: "https://developers.openai.com/changelog"
    publisher: "OpenAI"
  - title: "GPT-6.2 Cyber model page"
    url: "https://developers.openai.com/api/docs/models/gpt-6.2-cyber"
    publisher: "OpenAI"
impact: monitor
summary: "OpenAI API changelog 於 2026-12-21 列出 GPT-6.2 Cyber：僅限獲核准組織在 Responses API 用於漏洞調查與修補驗證，輸入 $40／輸出 $200 每百萬 token。"
impact_summary: "推論：僅對已加入 Daybreak Red 的資安團隊相關；一般用戶無法使用，GPT-6 Cyber 用戶切換前須先確認權限。"
---

## 已確認事實

- OpenAI API changelog 於 Dec 21, 2026 列出：獲核准的組織可在 Responses API 用 GPT-6.2 Cyber 調查程式碼與二進位檔的漏洞並驗證修補；GPT-6 Cyber 用戶切換前應先確認存取權。
- 模型頁：`gpt-6.2-cyber`，僅文字，context 1,050,000 tokens，最大輸入 922,000、最大輸出 128,000；需 Daybreak Red 存取與 GPT-6.2 Cyber 核准，請求設 `access_programs.cyber` 為 `daybreak_red`；ZDR 需 Private Safety Processing。
- 模型頁價格（每百萬 token）：輸入 $40（超過 272K 為 $80），cached 輸入 $2／$4，輸出 $200（超過 272K 為 $300）。
- 模型頁未載明發布日期；事件日期採 changelog 條目日期。
- 讀取方式：實際讀取 changelog 與模型頁（WebFetch 摘要；changelog 約 11.7K 字元未讀）。

## 對我的影響（推論）

- 以下為推論：價格高、需核准，定位為專業資安工作流；一般開發者無需動作。

## 仍待確認

- 申請 Daybreak Red 的資格與流程：未驗證。
- 與 GPT-6 Cyber 的能力差異：未驗證。
