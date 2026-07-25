# caveman-commit

精簡的 Conventional Commits。講「為什麼」，不講「做了什麼」。

## 這個 skill 做什麼

以 Conventional Commits 格式產生 commit message。主旨 ≤50 字元，硬上限 72。祈使語氣。只有在「為什麼」不夠明顯、或有 breaking change 時才寫 body。不加 AI 署名、不寫「this commit does X」、專案沒在用就不放 emoji。breaking change、安全性修補、資料遷移、revert 這四種一律要寫 body——未來除錯的人需要這些脈絡。

只輸出訊息本身。不 stage、不 commit、不 amend。

## 怎麼叫用

```
/caveman-commit
```

也會被 "write a commit"、"commit message"、"generate commit" 這類說法觸發。

## 輸出範例

Diff：新增使用者個人檔案的 endpoint。

```
feat(api): add GET /users/:id/profile

Mobile client needs profile data without the full user payload
to reduce LTE bandwidth on cold-launch screens.

Closes #128
```

Diff：破壞相容性的 API 改名。

```
feat(api)!: rename /v1/orders to /v1/checkout

BREAKING CHANGE: clients on /v1/orders must migrate to /v1/checkout
before 2026-06-01. Old route returns 410 after that date.
```

## 延伸閱讀

- [`SKILL.md`](./SKILL.md) — 給 LLM 看的完整指示
- [Caveman README](../../README.md) — repo 總覽
