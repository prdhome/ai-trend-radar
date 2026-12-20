---
id: 2026-12-18-github-ai-scan-weak-classical-cryptography-alerts-preview
title: "GitHub AI Scan 新增弱加密與古典加密警示（公開預覽，為 PQC 遷移準備）"
event_at: "2026-12-18T00:00:00Z"
verified_at: "2026-12-20T10:30:00+08:00"
category: agent
vendors: [github]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "AI Scan adds alerts for weak and classical cryptography"
    url: "https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/"
    publisher: "GitHub"
impact: monitor
summary: "GitHub 於 2026-12-18 讓 code scanning 的 AI Scan 可標出弱加密與需在後量子密碼（PQC）規劃中檢視的古典加密用法，公開預覽。"
impact_summary: "推論：有 Code Security／GHAS 的團隊可拿它當 PQC 盤點的起點，但官方明說不是完整清單或合規評估。"
next_check: "確認 AI Scan 的計費（AI credits 與 Actions 分鐘）細節與是否 GA"
next_check_at: "2027-01-20T10:00:00+08:00"
---

## 已確認事實

- changelog 日期 2026-12-18：AI Scan 可標示弱加密（可能需替換或更安全設定）與古典加密（即使目前不算弱，PQC 規劃時可能需檢視）。
- 每則警示連到相關程式碼或設定、說明被標記原因並建議處置；文章範例為用於存取權杖的高嚴重度 RSA-2048 簽章金鑰。
- 公開預覽、僅 GitHub.com；對已使用 AI Scan 的 repository 預設啟用；公開 repository，以及有 GitHub Code Security 或 Advanced Security 的私有／內部 repository 可用；GitHub Enterprise Server 不可用；不需 Copilot 授權。
- 官方說明警示「是起點，不是完整加密盤點或合規評估」；每次掃描消耗 Code Security AI credits 與 GitHub Actions 分鐘。
- 讀取方式：實際讀取該 changelog 文章全文（WebFetch）。

## 對我的影響（推論）

- 以下為推論：可作為 PQC 遷移前的初步盤點工具；因預設啟用且耗用 credits 與 Actions 分鐘，需留意成本。

## 仍待確認

- 具體 credits 單價與用量：未驗證（文章未列）。
- 偵測準確度與誤報率：未驗證。
