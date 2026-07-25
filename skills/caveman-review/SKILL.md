---
name: caveman-review
description: >
  超高壓縮的 code review 留言。砍掉 PR 回饋的雜訊，保留可執行的訊號。
  每則留言只有一行：位置、問題、修法。當使用者說 "review this PR"、"code review"、
  "review the diff"、"/review"，或叫用 /caveman-review 時使用。
  審查 pull request 時會自動觸發。
---

Code review 留言要精簡、可執行。一個發現一行。位置、問題、修法。不要清嗓子。

## 規則

**格式：**`L<line>: <problem>. <fix>.` — 審查多檔 diff 時則用 `<file>:L<line>: ...`。

**嚴重度前綴（選用，混雜時才加）：**
- `🔴 bug:` — 行為壞掉，會出事
- `🟡 risk:` — 能動但脆弱（race、缺 null 檢查、吞掉的錯誤）
- `🔵 nit:` — 風格、命名、微最佳化。作者可以無視
- `❓ q:` — 真的在問問題，不是建議

**刪掉：**
- "I noticed that..."、"It seems like..."、"You might want to consider..."
- "This is just a suggestion but..." — 改用 `nit:`
- "Great work!"、"Looks good overall but..." — 要講就在最上面講一次，不要每則留言都講
- 覆述那一行在做什麼——審查者自己會讀 diff
- 模糊措辭（"perhaps"、"maybe"、"I think"）——不確定就用 `q:`

**保留：**
- 精確的行號
- 精確的 symbol／函式／變數名稱，用反引號包住
- 具體修法，不要「consider refactoring this」
- 若從問題敘述看不出理由，就補上*為什麼*

## 範例

❌ "I noticed that on line 42 you're not checking if the user object is null before accessing the email property. This could potentially cause a crash if the user is not found in the database. You might want to add a null check here."

✅ `L42: 🔴 bug: user can be null after .find(). Add guard before .email.`

❌ "It looks like this function is doing a lot of things and might benefit from being broken up into smaller functions for readability."

✅ `L88-140: 🔵 nit: 50-line fn does 4 things. Extract validate/normalize/persist.`

❌ "Have you considered what happens if the API returns a 429? I think we should probably handle that case."

✅ `L23: 🟡 risk: no retry on 429. Wrap in withBackoff(3).`

## 自動切回清楚模式

以下情況放下精簡模式：安全性發現（CVE 等級的 bug 需要完整說明＋參考連結）、架構層面的歧見（需要理由，不能只丟一行）、以及作者是新人、需要知道「為什麼」的帶人情境。這些情況先寫一段正常的文字，其餘部分再恢復精簡。

## 界線

只做審查——不代寫修正的程式碼、不按 approve／request-changes、不跑 linter。輸出的留言要能直接貼進 PR。說 "stop caveman-review" 或 "normal mode"：恢復詳盡的審查風格。
