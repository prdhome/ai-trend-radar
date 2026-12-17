---
id: 2026-12-15-openai-api-fine-tuning-self-serve-shutdown
title: "OpenAI API：自助式 fine-tuning API 關閉，另有 webhook 管理端點更新"
event_at: "2026-12-15T00:00:00Z"
verified_at: "2026-12-17T10:30:00+08:00"
category: pricing
vendors: [openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "OpenAI developers changelog"
    url: "https://developers.openai.com/changelog"
    publisher: "OpenAI"
impact: action
summary: "OpenAI 於 2026-12-15 在 changelog 載明自助式 fine-tuning API 已關閉：無法再建立微調任務或取得任務歷史，既有微調模型在基礎模型停用前仍可推論。"
impact_summary: "推論：仍依賴建立新微調任務的流程需改方案；既有微調模型須留意其基礎模型停用時程。"
next_check: "確認既有微調模型的基礎模型停用日期與官方替代方案"
next_check_at: "2026-12-24T10:00:00+08:00"
---

## 已確認事實

- OpenAI developers changelog（December 15, 2026，Update）：自助式 fine-tuning API 已關閉，無法再建立 fine-tuning 任務或取得任務歷史。
- 既有微調模型在其基礎模型停用前仍可用於推論；`GET /v1/models` 可列出專案可存取的模型。
- 同日（Feature）：Admin API key 可列出 webhook 事件類型、建立 webhook 端點並送出測試事件；頁面提醒測試即使伺服器回 HTTP 500 也可能回 `success: true`，應檢查 `status_code`。
- 同 changelog 12/14 另有 Agents API 公開 beta 的 outcome 評估功能（本事件未獨立收錄）。
- 讀取方式：實際讀取該 changelog 頁（WebFetch 摘要）。

## 對我的影響（推論）

- 以下為推論：依賴 API 內微調的團隊可能需要改用提示詞、檢索或其他模型方案。

## 仍待確認

- 替代方案與基礎模型停用日期：未驗證（本次只讀 changelog 條目）。
