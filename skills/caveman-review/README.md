# caveman-review

一行式 PR 留言。位置、問題、修法。不清嗓子。

## 這個 skill 做什麼

以 `L<line>: <severity> <problem>. <fix>.` 格式產生 code review 留言。一個發現一行。嚴重度 emoji：🔴 bug、🟡 risk、🔵 nit、❓ 問題。刪掉 "I noticed that..."、模糊措辭，以及覆述 diff 已經寫明的內容。保留精確行號、反引號包住的 symbol，以及具體修法。

自動切回清楚模式：遇到 CVE 等級的安全性發現、架構層面的歧見，以及作者需要知道「為什麼」的帶人情境時，放下精簡模式。其餘部分再恢復精簡。

只產出留言——不按 approve、不 request changes、不跑 linter。

## 怎麼叫用

```
/caveman-review
```

也會被 "review this PR"、"code review"、"review the diff" 觸發。

## 輸出範例

```
L42: 🔴 bug: user can be null after .find(). Add guard before .email.
L88-140: 🔵 nit: 50-line fn does 4 things. Extract validate/normalize/persist.
L23: 🟡 risk: no retry on 429. Wrap in withBackoff(3).
L107: ❓ q: why drop the cache here? Reads on next request will miss.
```

## 延伸閱讀

- [`SKILL.md`](./SKILL.md) — 給 LLM 看的完整指示
- [Caveman README](../../README.md) — repo 總覽
