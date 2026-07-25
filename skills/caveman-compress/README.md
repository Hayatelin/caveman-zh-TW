<p align="center">
  <img src="https://em-content.zobj.net/source/apple/391/rock_1faa8.png" width="80" />
</p>

<h1 align="center">caveman-compress</h1>

<p align="center">
  <strong>記憶檔變小。每個 session 都省 token。</strong>
</p>

---

一個 Claude Code skill，把你的專案記憶檔（`CLAUDE.md`、待辦、偏好設定）壓成 caveman 格式——之後每個 session 自動少載入一堆 token。

Claude 每次開 session 都讀 `CLAUDE.md`。檔案大，成本就大。Caveman 讓檔案變小。成本永遠降下去。

## 它做什麼

```
/caveman-compress CLAUDE.md
```

```
CLAUDE.md          ← 壓縮版（Claude 讀這個——每個 session 少吃 token）
CLAUDE.original.md ← 人類可讀的備份（你編輯這個）
```

原檔絕不遺失。你可以讀、可以改 `.original.md`。改完再跑一次 skill 重新壓縮。

## 實測數據

真實專案檔案的真實結果：

| 檔案 | 原始 | 壓縮後 | 省下 |
|------|----------:|----------:|------:|
| `claude-md-preferences.md` | 706 | 285 | **59.6%** |
| `project-notes.md` | 1145 | 535 | **53.3%** |
| `claude-md-project.md` | 1122 | 636 | **43.3%** |
| `todo-list.md` | 627 | 388 | **38.1%** |
| `mixed-with-code.md` | 888 | 560 | **36.9%** |
| **平均** | **898** | **481** | **46%** |

所有驗證全數通過 ✅ — 標題、程式碼區塊、URL、檔案路徑完全保留。

## 壓縮前／壓縮後

<table>
<tr>
<td width="50%">

### 📄 原始（706 tokens）

> "I strongly prefer TypeScript with strict mode enabled for all new code. Please don't use `any` type unless there's genuinely no way around it, and if you do, leave a comment explaining the reasoning. I find that taking the time to properly type things catches a lot of bugs before they ever make it to runtime."

</td>
<td width="50%">

### <img src="../../docs/assets/dancing-rock.svg" width="20" height="20" alt="rock"/> Caveman（285 tokens）

> "Prefer TypeScript strict mode always. No `any` unless unavoidable — comment why if used. Proper types catch bugs early."

</td>
</tr>
</table>

**同樣的指示。少 60% token。每。一。個。Session。**

## 安全性

`caveman-compress` 被 Snyk 標為 High Risk，原因是靜態分析偵測到 subprocess 與檔案 I/O 的模式。這是誤判——完整說明請見 [SECURITY.md](./SECURITY.md)，裡面講清楚這個 skill 做什麼、不做什麼。

## 安裝

Compress 內建在 `caveman` plugin 裡。裝一次 `caveman`，之後就能用 `/caveman-compress`。

如果你需要本地檔案，compress skill 位於：

```bash
caveman-compress/
```

**需求：**Python 3.10+

## 用法

```
/caveman-compress <filepath>
```

範例：
```
/caveman-compress CLAUDE.md
/caveman-compress docs/preferences.md
/caveman-compress todos.md
```

### 哪些檔案可以壓

| 類型 | 壓縮？ |
|------|-----------|
| `.md`、`.txt`、`.rst`、`.typ`、`.typst`、`.tex` | ✅ 可以 |
| 無副檔名的自然語言檔 | ✅ 可以 |
| `.py`、`.js`、`.ts`、`.json`、`.yaml` | ❌ 跳過（程式碼／設定） |
| `*.original.md` | ❌ 跳過（備份檔） |

## 它怎麼運作

```
/caveman-compress CLAUDE.md
        ↓
判斷檔案類型            （不耗 token）
        ↓
Claude 進行壓縮         （耗 token——一次呼叫）
        ↓
驗證輸出                （不耗 token）
  檢查：標題、程式碼區塊、URL、檔案路徑、項目符號
        ↓
若有錯誤：Claude 只修被挑出來的問題          （耗 token——定點修正）
  不重新壓縮——只修補壞掉的部分
        ↓
最多重試 2 次
        ↓
寫入壓縮版 → CLAUDE.md
寫入原始版 → CLAUDE.original.md
```

只有兩件事會耗 token：初次壓縮，以及驗證失敗時的定點修正。其他全是本機 Python。

## 什麼會被保留

Caveman 壓的是自然語言。它絕不碰：

- 程式碼區塊（` ``` ` 圍住的或縮排的）
- 行內程式碼（`` `反引號內容` ``）
- URL 與連結
- 檔案路徑（`/src/components/...`）
- 指令（`npm install`、`git commit`）
- 技術術語、函式庫名稱、API 名稱
- 標題（文字完全保留）
- 表格（結構保留，儲存格文字壓縮）
- 日期、版本號、數值

## 這為什麼重要

`CLAUDE.md` 在**每次 session 開始**時載入。一個 1000 token 的專案記憶檔，每次開專案都要付一次。100 個 session 就是 100,000 token 的額外開銷——而且只是為了你早就寫好的脈絡。

Caveman 平均砍掉約 46%。同樣的指示。同樣的準確度。少一堆浪費。

```
┌────────────────────────────────────────────┐
│  每檔 TOKEN 省下量        █████       46%  │
│  受惠的 SESSION 比例      ██████████ 100%  │
│  資訊保留程度             ██████████ 100%  │
│  設定時間                 █            1x  │
└────────────────────────────────────────────┘
```

## Caveman 家族的一員

這個 skill 屬於 [caveman](https://github.com/JuliusBrussee/caveman) 工具組——讓 Claude 用更少 token，又不損失準確度。

- **caveman** — 讓 Claude *講話*像 caveman（輸出 token 砍約 65%）
- **caveman-compress** — 讓 Claude *讀*得更少（context token 砍約 46%）
