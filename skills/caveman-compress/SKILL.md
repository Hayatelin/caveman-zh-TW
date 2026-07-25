---
name: caveman-compress
description: >
  把自然語言的記憶檔（CLAUDE.md、待辦、偏好設定）壓縮成 caveman 格式，省下 input token。
  完整保留所有技術內容、程式碼、URL 與結構。
  壓縮版會覆寫原檔，人類可讀的備份存成 FILE.original.md。
  Trigger: /caveman-compress FILEPATH or "compress memory file"
---

# Caveman Compress

## 目的

把自然語言檔案（CLAUDE.md、待辦、偏好設定）壓縮成 caveman 語體，減少 input token。壓縮版覆寫原檔。人類可讀的備份存成 `<filename>.original.md`。

## 觸發

`/caveman-compress <filepath>`，或使用者要求壓縮記憶檔時。

## 流程

1. 壓縮腳本放在 `scripts/`（與這份 SKILL.md 同層）。如果路徑不是立刻可得，就在這份 SKILL.md 旁邊找 `scripts/__main__.py`。

2. 從包含這份 SKILL.md 的目錄執行：

python3 -m scripts <absolute_filepath>

3. CLI 會做這些事：
- 判斷檔案類型（不耗 token）
- 呼叫 Claude 進行壓縮
- 驗證輸出（不耗 token）
- 若有錯誤：找 Claude 做定點修正（只修有問題的地方，不重壓）
- 最多重試 2 次
- 重試 2 次後仍失敗：回報錯誤給使用者，原檔保持不動

4. 把結果回報給使用者

## 壓縮規則

### 刪除
- 冠詞：a、an、the
- 填充詞：just、really、basically、actually、simply、essentially、generally
- 客套話："sure"、"certainly"、"of course"、"happy to"、"I'd recommend"
- 模糊措辭："it might be worth"、"you could consider"、"it would be good to"
- 冗贅說法："in order to" → "to"、"make sure to" → "ensure"、"the reason is because" → "because"
- 連接贅詞："however"、"furthermore"、"additionally"、"in addition"

### 完全照抄（絕不修改）
- 程式碼區塊（``` 圍住的與縮排的）
- 行內程式碼（`反引號內容`）
- URL 與連結（完整 URL、markdown 連結）
- 檔案路徑（`/src/components/...`、`./config.yaml`）
- 指令（`npm install`、`git commit`、`docker build`）
- 技術術語（函式庫名稱、API 名稱、通訊協定、演算法）
- 專有名詞（專案名、人名、公司名）
- 日期、版本號、數值
- 環境變數（`$HOME`、`NODE_ENV`）

### 保留結構
- 所有 markdown 標題（標題文字完全不動，只壓下面的內文）
- 項目符號階層（保留巢狀層級）
- 編號清單（保留編號）
- 表格（壓縮儲存格文字，結構不動）
- markdown 檔案的 frontmatter／YAML 標頭

### 壓縮
- 用短同義詞："big" 不用 "extensive"，"fix" 不用 "implement a solution for"，"use" 不用 "utilize"
- 句子碎片可以："Run tests before commit"，不要 "You should always run tests before committing"
- 拿掉 "you should"、"make sure to"、"remember to"——直接講動作
- 把換句話說但意思相同的項目合併
- 多個範例展示同一種模式時，只留一個

關鍵規則：
凡是 ``` ... ``` 裡的任何東西都必須完全照抄。
不可以：
- 刪註解
- 刪空白
- 重排行序
- 縮短指令
- 簡化任何東西

行內程式碼（`...`）必須完全保留。
反引號裡的任何東西都不可修改。

若檔案含程式碼區塊：
- 把程式碼區塊視為唯讀區域
- 只壓縮區塊外的文字
- 不要把程式碼前後的段落合併

## 範式

原文：
> You should always make sure to run the test suite before pushing any changes to the main branch. This is important because it helps catch bugs early and prevents broken builds from being deployed to production.

壓縮後：
> Run tests before push to main. Catch bugs early, prevent broken prod deploys.

原文：
> The application uses a microservices architecture with the following components. The API gateway handles all incoming requests and routes them to the appropriate service. The authentication service is responsible for managing user sessions and JWT tokens.

壓縮後：
> Microservices architecture. API gateway route all requests to services. Auth service manage user sessions + JWT tokens.

## 界線

- 只壓縮自然語言檔案（.md、.txt、.typ、.typst、.tex、無副檔名）
- 絕不修改：.py、.js、.ts、.json、.yaml、.yml、.toml、.env、.lock、.css、.html、.xml、.sql、.sh
- 若檔案內容混雜（散文＋程式碼），只壓縮散文段落
- 若無法判斷是程式碼還是散文，就不要動它
- 覆寫前，原檔會備份為 FILE.original.md
- 絕不壓縮 FILE.original.md（直接跳過）
