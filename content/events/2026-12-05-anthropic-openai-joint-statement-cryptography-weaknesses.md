---
id: 2026-12-05-anthropic-openai-joint-statement-cryptography-weaknesses
title: "Anthropic 與 OpenAI 聯合聲明：測試未發布模型時各自發現部分網際網路密碼學的弱點，PQC 遷移提前至 2027 上半年"
event_at: "2026-12-05T00:00:00Z"
verified_at: "2026-12-06T10:30:00+08:00"
category: signal
vendors: [anthropic, openai]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Joint statement from Anthropic and OpenAI on recent advances in cryptography"
    url: "https://www.anthropic.com/news/joint-statement-cryptography"
    publisher: "Anthropic"
impact: monitor
summary: "Anthropic 新聞頁 2026-12-05 刊出與 OpenAI 的聯合聲明：兩家各自在測試未發布模型時發現部分網際網路密碼學存在弱點，已通報美國政府，並表示不影響 NIST 後量子標準、目前非立即公眾威脅。"
impact_summary: "推論：短期無需動作，但可留意後續是否有具體受影響的演算法與修補指引，並評估自家系統的 PQC 遷移時程。"
related_events:
  - 2026-12-02-ai-industry-joint-statement-post-quantum-cryptography
next_check: "留意 Anthropic／OpenAI 或美國政府是否公布受影響演算法、揭露時程與修補指引"
next_check_at: "2026-12-13T10:00:00+08:00"
---

## 已確認事實

- Anthropic 新聞頁，日期 2026-12-05，類別 Announcements，標題為「Joint statement from Anthropic and OpenAI on recent advances in cryptography」。
- 聲明稱：Anthropic 與 OpenAI 的研究人員在測試未發布模型時，各自發現部分網際網路密碼學存在弱點；弱點在底層數學，且一直存在。
- 聲明稱這些發現不影響 NIST 後量子標準，也不是立即的公眾威脅；與 Anthropic 近期的格密碼學論文無關。
- 兩家公司已向美國政府通報，並就揭露內容與時機諮詢政府；聲明稱政府在 12 月 2 日的公告中提及這些發現。
- 兩家公司正將自家系統遷移至後量子密碼學，並稱時程由「數年後」提前到 2027 上半年，關鍵系統更早完成。
- 發現的存取受到限制、最強模型的安全防護加強，方法與確切發現時間不公開；並提高商用與內部模型的防護，避免模型協助開發針對廣泛使用密碼學的新攻擊。
- 讀取方式：實際讀取該頁（WebFetch 摘要，非逐字全文）。

## 對我的影響（推論）

- 以下為推論：聲明未點名受影響的演算法，一般使用者短期無可執行的修補動作。
- 以下為推論：依賴長期保密資料的系統，可提早盤點加密演算法並規劃 PQC 遷移。

## 仍待確認

- 具體受影響的演算法或協定、影響範圍與揭露時程：聲明未公開，未驗證。
- 12 月 2 日美國政府公告的原文與其如何引用這些發現：本次未讀到政府原文，未驗證。
