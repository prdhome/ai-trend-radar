---
id: 2026-11-30-claude-code-2-1-333-review-md-agent-stop
title: "Claude Code 2.1.333：/code-review 支援 REVIEW.md、可單獨停止 workflow 中的 agent、--allowedTools 解析變更"
event_at: "2026-11-30T00:00:00Z"
verified_at: "2026-12-01T10:30:00+08:00"
category: agent
vendors: [anthropic]
status: confirmed
source_type: official
weekly_rank: null
sources:
  - title: "Claude Code v2.1.333 release notes"
    url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.333"
    publisher: "Anthropic（GitHub）"
impact: monitor
summary: "Anthropic 於 2026-11-30 釋出 Claude Code 2.1.333：/code-review 本地審查會讀預設分支根目錄的 REVIEW.md、可停止 workflow 中單一 agent，並調整 --allowedTools／--tools 與 compaction 行為。"
impact_summary: "推論：用 --allowedTools 傳多個值的腳本與依賴 /compact 輸出的 mod 升級前需要檢查是否受影響。"
next_check: "確認 2.1.333 之後的版本是否調整 --allowedTools 解析或 compaction 行為。"
next_check_at: "2026-12-08T10:00:00+08:00"
related_events:
  - 2026-11-25-claude-code-2-1-332-mcp-skills-pre-skill-hook
---

## 已確認事實

- release 頁（v2.1.333，標示 30 Nov，頁面未顯示年份）新增：`/code-review` 本地審查會依預設分支根目錄的 `REVIEW.md`；Claude 可停止 workflow 中單一執行中的 agent 而其餘繼續；`claude plugin validate` 新增 `Runs` 清單；mod API 新增 `$.session.load`、`$.model.stream`。
- 修正：`claude -p` 在 macOS／Linux 於讀取端落後時遺失輸出尾端（現在最多等 30 秒並警告）；Linux 上建置時大量檔案建立／刪除造成記憶體暴增與 CPU 100%；`asyncRewake` hook 反覆以 exit code 2 結束造成無限喚醒（現在連續 8 次後停止，可用 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` 調整）；`/rewind` 誤刪檔案等。
- 行為變更：`--allowedTools`、`--tools` 遇到部分以多個值給定的清單會中止啟動（改為單一值，例如 `--allowedTools "Read,Edit,Write"`）；compaction 後不再重新附上上傳檔、下載檔與已存的工具結果；`/compact` 輸出改走 `session.append` 的 `compaction` door，依 `command` door 比對其輸出的 mod 會失效。
- VS Code：新增 `claudeCode.newLook` 設定、held message 的 Deny／Deliver／Always deliver 按鈕，並修正 Option+Enter 送出訊息的問題。
- 讀取方式：經 WebFetch 摘要擷取 release tag 頁；該頁約 330 條，上述僅為摘要所列部分，非逐條全文。

## 對我的影響（推論）

- 以下為推論：若 CI 或腳本以多個值傳 `--allowedTools`，升級後可能直接啟動失敗，應先在非關鍵環境測試。
- 以下為推論：想讓 `/code-review` 套用團隊規範的人可評估在預設分支放 `REVIEW.md`。

## 仍待確認

- REVIEW.md 的格式與優先順序細節：摘要未涵蓋，未驗證。
- 完整約 330 條變更中未被摘要列出的項目：未驗證。
