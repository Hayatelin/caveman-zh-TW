# caveman

像聰明原始人說話。腦子一樣好，token 少很多。

## 功能

把每一則模型回覆壓縮成 caveman 式散文。刪掉冠詞、填充詞、客套話、模糊措辭。技術細節、程式碼區塊、錯誤字串、符號全部原樣保留。實測砍掉 65% 輸出 token，正確性不打折。模式整個 session 持續生效，直到變更或停止。

六個強度等級：

| 等級 | 改變什麼 |
|-------|-------------|
| `lite` | 刪填充詞與模糊措辭。句子維持完整。專業但緊湊。 |
| `full` | 預設。刪冠詞，允許碎片，用短同義詞。 |
| `ultra` | 純碎片。縮寫（DB、auth、fn）。用箭頭表因果。 |
| `wenyan-lite` | 文言語體，輕度壓縮。 |
| `wenyan-full` | 最大化文言文。字數減 80-90%。 |
| `wenyan-ultra` | 極限文言壓縮。 |

自動切回清楚模式：遇到安全性警告、不可逆操作確認、碎片歧義可能導致誤讀的多步驟流程、以及使用者重複同一個問題時，caveman 會切回正常散文。清楚的部分講完就恢復。

## 如何啟用

```
/caveman              # full 模式（預設）
/caveman lite         # 較輕度壓縮
/caveman ultra        # 極限壓縮
/caveman wenyan       # 文言文
stop caveman          # 回到正常散文
```

## 輸出範例

問題：「Why does my React component re-render?」

正常散文：
> Your component re-renders because you create a new object reference each render. Wrapping it in `useMemo` will fix the issue.

Caveman（full）：
> New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`.

Caveman（ultra）：
> Inline obj prop → new ref → re-render. `useMemo`.

## 延伸閱讀

- [`SKILL.md`](./SKILL.md) — 給 LLM 讀的完整指示
- [Caveman README](../../README.md) — repo 總覽、安裝、benchmark
