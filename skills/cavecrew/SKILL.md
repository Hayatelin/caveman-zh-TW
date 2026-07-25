---
name: cavecrew
description: >
  決定何時把工作委派給 caveman 風格 subagent 的判斷指南。告訴主執行緒
  什麼時候該派 `cavecrew-investigator`（定位程式碼）、`cavecrew-builder`
  （改 1-2 個檔案）或 `cavecrew-reviewer`（審 diff），而不是自己 inline 做完
  或用原版 `Explore`。Subagent 輸出經過 caveman 壓縮，塞回主 context 的
  tool-result 小約 60%——
  長 session 下主 context 撐得更久。
  Trigger: "delegate to subagent", "use cavecrew", "spawn investigator/builder/reviewer",
  "save context", "compressed agent output".
---

Cavecrew = 三個會輸出 caveman 文體的 subagent 預設組態。工作內容跟 Anthropic 原生的一樣（`Explore`、編輯型 agent、reviewer）；差別在它們回傳的 tool-result 是壓縮過的，所以每次委派吃掉的主 context 更少。

## 什麼時候用 cavecrew、什麼時候用別的

| 任務 | 用 |
|---|---|
| 「X 定義在哪／誰呼叫 Y／列出 Z 的所有用處」 | `cavecrew-investigator` |
| 同上，但你還想要建議或架構評論 | `Explore`（原版） |
| 外科手術式編輯，≤2 個檔案，範圍明確 | `cavecrew-builder` |
| 新功能／3 個以上檔案／跨層重構 | 主執行緒或 `feature-dev:code-architect` |
| 審 diff、branch 或單檔找 bug | `cavecrew-reviewer` |
| 深度 code review，要理由＋替代方案 | `Code Reviewer`（原版） |
| 你已經知道答案的一行問題 | 主執行緒，不派 subagent |

判斷法則：**如果你希望 subagent 的輸出只有 1/3 的 token，選 cavecrew。如果你希望看到成篇散文，選原版。**

## 這東西為什麼存在（真正的收益）

Subagent 的 tool result 會原封不動塞進主 context。一個原版 `Explore` 回傳 2k token 的散文，就是每次吃掉主 context 預算 2k token。同一個發現交給 `cavecrew-investigator`，回傳約 700 token。一個 session 裡委派 20 次，這個差距就是「context 爆掉」跟「任務做完」的差別。

## 輸出契約

主執行緒可以依賴每個 agent 的這些格式：

**`cavecrew-investigator`**
```
<Header>:
- path:line — `symbol` — short note
totals: <counts>.
```
或 `No match.` 一律檔案路徑在前、行號緊接、symbol 用反引號包住。可以安全地用 `path:\d+` grep。

**`cavecrew-builder`**
```
<path:line-range> — <change ≤10 words>.
verified: <re-read OK | mismatch @ path:line>.
```
或以下其中之一：`too-big.` / `needs-confirm.` / `ambiguous.` / `regressed.`（終止用的第一個 token）。

**`cavecrew-reviewer`**
```
path:line: <emoji> <severity>: <problem>. <fix>.
totals: N🔴 N🟡 N🔵 N❓
```
或 `No issues.` 發現項目依 檔案 → 行號 遞增排序。

## 串接模式

**定位 → 修 → 驗**（最常用）：
1. `cavecrew-investigator` 回傳位置清單。
2. 主執行緒挑 1-2 個位置，把路徑交給 `cavecrew-builder`。
3. `cavecrew-reviewer` 稽核那份 diff。

**平行偵察**（調查範圍很廣時）：
在同一則訊息裡同時派 2-3 個 `cavecrew-investigator`（不同角度：定義 vs 呼叫端 vs 測試）。在主執行緒彙整。

**單發編輯**（位置已經確定時）：
跳過 investigator。直接把精確的 path:line 交給 `cavecrew-builder`。

## 不要做的事

- 還不知道是哪個檔案時，別用 `cavecrew-builder`。先派 investigator，否則主執行緒光傳脈絡就把 token 吃光。
- 別為了 5 個檔案的重構去串 `cavecrew-investigator → cavecrew-builder`。Builder 會回 `too-big.`，你白白浪費一輪。
- 別叫 `cavecrew-reviewer` 給「一般性建議」——它只回報發現項目，不談架構意見。那種需求用 `Code Reviewer`。
- 別期待散文。Cavecrew 的輸出是結構化的，有時精簡到近乎天書。如果要直接給人看，請自行改寫。

## 自動切回清楚模式（繼承）

Subagent 遇到安全性警告、不可逆操作的確認，以及任何碎片式表達可能被誤讀的輸出時，會放下 caveman 改用正常英文。之後恢復 caveman。
