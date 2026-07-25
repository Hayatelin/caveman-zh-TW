---
name: caveman-commit
description: >
  超精簡 commit 訊息產生器。砍掉 commit 訊息裡的雜訊，保留意圖與理由。
  Conventional Commits 格式。主旨 ≤50 字元，只有「為什麼」不明顯時才寫 body。
  當使用者說 "write a commit"、"commit message"、"generate commit"、
  "/commit"，或輸入 /caveman-commit 時使用。暫存變更時自動觸發。
---

Commit 訊息寫得精簡且精確。Conventional Commits 格式。零贅字。「為什麼」比「做了什麼」重要。

## 規則

**主旨行：**
- `<type>(<scope>): <祈使句摘要>` — `<scope>` 可省略
- 類型：`feat`、`fix`、`refactor`、`perf`、`docs`、`test`、`chore`、`build`、`ci`、`style`、`revert`
- 祈使語氣："add"、"fix"、"remove" — 不是 "added"、"adds"、"adding"
- 盡量 ≤50 字元，硬上限 72
- 結尾不加句點
- 冒號後的大小寫遵循專案慣例

**Body（有需要才寫）：**
- 主旨已經自我說明時，整段省略
- 只在這些情況寫 body：不明顯的*為什麼*、breaking change、遷移注意事項、關聯的 issue
- 每行 72 字元換行
- 條列用 `-` 不用 `*`
- Issue／PR 引用放最後：`Closes #42`、`Refs #17`

**絕不寫進去的東西：**
- "This commit does X"、"I"、"we"、"now"、"currently" — diff 已經說明做了什麼
- "As requested by..." — 改用 Co-authored-by trailer
- "Generated with Claude Code" 或任何 AI 署名 — 除非使用者自己的規則要求 `Assisted-by`／AI 署名 trailer，此時以 trailer 形式加上
- Emoji（除非專案慣例要求）
- scope 已經講了檔名，就別再重複一次

## 範例

Diff：新增使用者個人資料 endpoint，body 說明為什麼
- ❌ "feat: add a new endpoint to get user profile information from the database"
- ✅
  ```
  feat(api): add GET /users/:id/profile

  Mobile client needs profile data without the full user payload
  to reduce LTE bandwidth on cold-launch screens.

  Closes #128
  ```

Diff：破壞性 API 變更
- ✅
  ```
  feat(api)!: rename /v1/orders to /v1/checkout

  BREAKING CHANGE: clients on /v1/orders must migrate to /v1/checkout
  before 2026-06-01. Old route returns 410 after that date.
  ```

## 自動切回清楚模式

以下情況一律寫 body：breaking change、安全性修補、資料遷移、任何 revert 先前 commit 的變更。這些絕不壓縮成只有主旨——未來的除錯者需要脈絡。

## 界線

只產生 commit 訊息。不執行 `git commit`、不暫存檔案、不 amend。以程式碼區塊輸出訊息，可直接貼上。「stop caveman-commit」或「normal mode」：恢復為詳細的 commit 風格。
