---
description: 把常駐的 caveman 啟用規則放進目前的 repo，讓每個 IDE agent 都吃得到
argument-hint: "[--dry-run|--force] [--only <agent>]"
---

把各家的 caveman 規則檔（Cursor、Windsurf、Cline、Copilot、AGENTS.md）寫進目前的 repo，然後回報結果。

怎麼執行 init 腳本——挑第一個適用的：

1. 若目前 repo 裡存在 `src/tools/caveman-init.js`（代表你人在 caveman 的 checkout 內），執行：`node src/tools/caveman-init.js $ARGUMENTS`
2. 否則下載並執行獨立腳本（它是自足的，支援 stdin 執行）：`curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/src/tools/caveman-init.js | node - $ARGUMENTS`

若使用者沒有傳 `--force`，先用 `--dry-run`，這樣才不會默默蓋掉既有的規則檔。
