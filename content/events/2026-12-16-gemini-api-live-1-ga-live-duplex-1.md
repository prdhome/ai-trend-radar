---
id: 2026-12-16-gemini-api-live-1-ga-live-duplex-1
title: "Gemini API：gemini-live-1 GA、發布 gemini-live-duplex-1 與 Live Interactions API 的 WebRTC"
event_at: "2026-12-16T00:00:00Z"
verified_at: "2026-12-17T10:30:00+08:00"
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
summary: "Google 於 2026-12-16 讓 gemini-live-1 正式 GA，並在 v1beta 發布全雙工的 gemini-live-duplex-1；Live Interactions API 新增 WebRTC 與 WebSocket 串流。"
impact_summary: "推論：做即時語音／視訊代理的團隊可評估改用 Live Interactions API；全雙工模型有並行 session 上限，不適合常駐型應用。"
related_events:
  - 2026-12-10-gemini-api-gemini-transcribe-1-and-live-1
next_check: "確認 gemini-live-1 與 duplex 的單價與 gemini-4-live 的停用時程"
next_check_at: "2026-12-23T10:00:00+08:00"
---

## 已確認事實

- Gemini API changelog（December 16, 2026）：`gemini-live-1` GA（免費與付費層），支援 Live Interactions API（WebRTC、WebSocket）與 `BidiGenerateContent`（WebSocket）；頁面稱多步驟工具完成度提升、支援 70+ 語言、2,000+ 預設聲音。`gemini-4-live` 仍可用，現有 `BidiGenerateContent` 整合無宣布停用日。
- `gemini-live-duplex-1` 於 `v1beta` 發布，僅經 Live Interactions API（WebRTC、WebSocket）；支援全雙工對話、1 FPS 即時鏡頭／螢幕影像與打斷；有分級的並行 session 上限，頁面稱不適合常駐型應用。
- Live Interactions API 新增 WebRTC（`/v1beta/interactions/{id}:webrtc`）與 WebSocket 串流、interaction 範圍的暫時 `auth_tokens`，`@google/genai` 新增 `InteractionWebRTCTransport`。
- 讀取方式：實際讀取該 changelog 頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：即時語音產品可能受益於 WebRTC 傳輸，但需自行測試延遲與成本。

## 仍待確認

- 兩個模型的單價與並行上限數值：未驗證（本次未讀定價頁）。
