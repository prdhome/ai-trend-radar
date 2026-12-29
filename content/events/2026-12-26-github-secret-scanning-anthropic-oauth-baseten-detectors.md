---
id: 2026-12-26-github-secret-scanning-anthropic-oauth-baseten-detectors
title: "GitHub secret scanning 新增 Anthropic OAuth 與 Baseten 等偵測器"
event_at: "2026-12-26T00:00:00Z"
verified_at: "2026-12-29T10:30:00+08:00"
category: signal
vendors: [github, anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Secret scanning adds Anthropic and Baseten detectors"
    url: "https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/"
    publisher: "GitHub"
impact: monitor
summary: "GitHub 於 2026-12-26 讓 secret scanning 新增 6 種密鑰類型偵測，含三種 Anthropic OAuth 憑證與 Baseten API key。"
impact_summary: "推論：用 Anthropic OAuth 整合的團隊，誤提交憑證時更可能被 GitHub 擋下或告警；實際涵蓋與誤報率未驗證。"
---

## 已確認事實

- changelog 日期 2026-12-26：secret scanning 新增 6 種偵測：Anthropic OAuth access token、client secret、refresh token；Baseten API key；LogicMonitor SCIM token；Stone Pagamentos Transactional PRD API key。
- 發現公開 repository 內的 Baseten API key 時，GitHub 透過 secret scanning 合作夥伴計畫通知 Baseten 以便撤銷或輪替。
- 三種 Anthropic OAuth 類型預設啟用 push protection（文章內文僅提 token 與 client secret，表格另列 refresh token）。
- 公開 repository 免費；組織擁有的私有／內部 repository 需 GitHub Secret Protection。
- 讀取方式：實際讀取該 changelog 文章（WebFetch，經摘要回傳）。

## 對我的影響（推論）

- 以下為推論：使用 Anthropic OAuth 的自建整合，憑證誤進 repo 時多一道防線；與 Claude Code 本身行為無直接關係。

## 仍待確認

- 偵測器是否含有效性檢查：文章未提，未驗證。
- push protection 是否涵蓋 refresh token：文章內文與表格說法不一，未驗證。
