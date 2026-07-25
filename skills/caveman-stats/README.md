# caveman-stats

真實的 session token 帳單。不是 AI 估的。

## 這個 skill 做什麼

直接讀取目前的 Claude Code session log，回報實際的 input／output token 用量，以及對照非 caveman 基準線的估算節省量。數字來自磁碟上的 JSONL session log——模型本身不計算也不估算。輸出由 `caveman-mode-tracker` hook 注入，它攔截 `/caveman-stats`，並把格式化好的統計資料當作 blocked-decision 的 reason 回傳。

每次執行也會寫入一個累計節省量的 suffix 檔，供 statusline 徽章使用（`⛏ 12.4k`）。

## 怎麼叫用

```
/caveman-stats
```

## 輸出範例

```
Session: 47 turns
Input:   12,304 tokens
Output:   3,891 tokens (caveman)
Baseline: 11,247 tokens (estimated without caveman)
Saved:    7,356 tokens (~65%)
```

## 延伸閱讀

- [`SKILL.md`](./SKILL.md) — hook 契約與運作機制
- [Caveman README](../../README.md) — repo 總覽
