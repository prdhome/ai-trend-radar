---
id: 2026-12-10-anthropic-risk-report-updates-ai-rd-uncertain
title: "Anthropic 更新 8 月風險報告：失準風險升為「low」、自動化 AI R&D 風險升為「uncertain」，下一代前沿模型預訓練延到 1 月"
event_at: "2026-12-10T00:00:00Z"
verified_at: "2026-12-11T10:30:00+08:00"
category: signal
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Updating the alignment and AI R&D risk assessments from our August Risk Report"
    url: "https://www.anthropic.com/news/risk-report-updates"
    publisher: "Anthropic"
impact: monitor
summary: "Anthropic 於 2026-12-10 發布風險報告更新：失準造成災難性風險由「very low 證據、以 low 保守標示」改為「low」，自動化 AI R&D 風險由「low」改為「uncertain」，並稱下一代前沿模型預訓練延到 1 月。"
impact_summary: "推論：短期不影響現有 API 與定價；但下一代前沿模型的發布時程可能順延，規劃升級時不宜假設近期出現。"
related_events:
  - 2026-12-04-anthropic-measuring-capabilities-pacing-frontier
next_check: "留意 Anthropic 是否宣布預訓練恢復或延後，以及 14 天等待期的後續修訂"
next_check_at: "2027-01-12T10:00:00+08:00"
---

## 已確認事實

- Anthropic 新聞頁，日期 2026-12-10，為 8 月風險報告的兩項更新（失準風險、自動化 AI R&D 風險）；文中為定性評級，未給數值機率。
- 失準：災難性風險評為「low」；8 月證據指向「very low」，但當時因分析數起資安評測事件而保守標為「low」。文章稱本次調整並非來自內部事件，而是目前最佳模型（文中稱「Model 7」）能力明顯高於 8 月涵蓋的模型，使信心較難維持；並稱評估部分仰賴主觀判斷。
- 自動化 AI R&D：災難性風險由「low」改為「uncertain」；主因是安全（資安）——文章稱沒有任何前沿開發者的防護足以阻擋最精密、資源最充足的攻擊者竊取模型權重。模型尚未完全自動化 AI R&D，但已出現模型從頭到尾自行開發出可直接上線的改進。
- 緩解：下一代前沿模型的預訓練延到 1 月（進度不佳會再延）；小規模研發、實驗性預訓練與既有基礎模型的後訓練未暫停；測試中的「14 天等待期」（新前沿模型用於能力研發前）不適用於這次評估的模型，且可能修訂。
- 其他：Model 7 的 RL 與內部部署前先寫風險評估；未來前沿模型在預訓練與外部部署前都要評估，並須 Responsible Scaling Officer 核准；最強模型的訓練與運行現在需使用高度受限的運算叢集。
- 讀取方式：實際讀取該文章頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：預訓練延後可能使下一代前沿模型晚於原先預期，現有 Claude 模型與定價短期應維持不變。
- 以下為推論：對一般使用者無需動作，屬監測項目。

## 仍待確認

- 「Model 7」是否對應任何已發布或即將發布的產品名稱：文章未說明，未驗證。
- 「延到 1 月」是否影響任何公開發布時程：未驗證。
