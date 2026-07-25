# cavecrew

判斷指南。什麼時候該把工作委派給 caveman subagent，而不是自己 inline 做完。

## 這個 skill 做什麼

告訴主執行緒什麼時候該派 caveman 風格的 subagent、什麼時候用原版的對應 agent。收益在於：subagent 的 tool-result 會原封不動塞回主 context，而 caveman 輸出大約只有原版散文的 1/3。一個 session 裡委派 20 次，這就是「context 爆掉」跟「任務做完」的差別。

三個 subagent：

| Subagent | 工作 | 什麼時候用 |
|----------|-----|----------|
| `cavecrew-investigator` | 定位程式碼（唯讀） | 「X 定義在哪／誰呼叫 Y／列出 Z 的所有用處」 |
| `cavecrew-builder` | 外科手術式編輯，1-2 個檔案 | 範圍明確，≤2 個檔案。3 個以上直接拒絕。 |
| `cavecrew-reviewer` | 審 diff／單檔 | 一行一個發現，附嚴重度 emoji |

想要散文、架構評論或推理過程時，用原版的 `Explore` 或 `Code Reviewer`。一行就能回答的問題、以及 3 個檔案以上的重構，直接用主執行緒。

這個 skill 是判斷指南，不是 slash command。對話中提到委派時就會啟用。

## 怎麼叫用

由 "delegate to subagent"、"use cavecrew"、"spawn investigator"、"save context"、"compressed agent output" 這類說法觸發。

## 串接範例

定位 → 修 → 驗（最常用）：

1. `cavecrew-investigator` 回傳位置清單（`path:line — symbol — note`）
2. 主執行緒挑 1-2 個位置，把路徑交給 `cavecrew-builder`
3. `cavecrew-reviewer` 稽核產出的 diff

平行偵察：在同一則訊息裡同時派 2-3 個 `cavecrew-investigator`，各自負責不同角度（定義、呼叫端、測試）。在主執行緒彙整。

## 模型覆寫

預設情況下，`cavecrew-reviewer` 與 `cavecrew-investigator` 的 frontmatter 釘死 `model: haiku`；`cavecrew-builder` 沒有 `model:` 這行（沿用 API session 預設）。啟動 Claude Code 前在 shell 設環境變數，即可逐一覆寫：

| 環境變數 | Agent |
|---|---|
| `CAVECREW_REVIEWER_MODEL` | `cavecrew-reviewer` |
| `CAVECREW_BUILDER_MODEL` | `cavecrew-builder` |
| `CAVECREW_INVESTIGATOR_MODEL` | `cavecrew-investigator` |

範例——reviewer 跑 sonnet，其餘維持預設：

```sh
export CAVECREW_REVIEWER_MODEL=sonnet
```

模型名稱字串跟你在任何 Claude Code agent frontmatter 裡寫的一樣（例如 `haiku`、`sonnet`、`opus`）。

覆寫只會 patch 已安裝 agent frontmatter 裡的 `model:` 那一行；prompt 本體不動，仍會持續收到上游更新。僅限 plugin 安裝方式——純 hook 安裝沒有本地 agent 檔案可以 patch。未設定或留空 = 不變更。這個 patch 會留在已安裝的檔案裡，直到 plugin 更新或重裝為止。

## 延伸閱讀

- [`SKILL.md`](./SKILL.md) — 完整決策矩陣與輸出契約
- [`agents/cavecrew-investigator.md`](../../agents/cavecrew-investigator.md)
- [`agents/cavecrew-builder.md`](../../agents/cavecrew-builder.md)
- [`agents/cavecrew-reviewer.md`](../../agents/cavecrew-reviewer.md)
- [Caveman README](../../README.md) — repo 總覽
