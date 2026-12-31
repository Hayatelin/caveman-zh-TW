# Caveman 繁體中文版（caveman-zh-TW）

## 版本說明：本 repo 已停止更新

這裡的翻譯大致對應原版 2026-07-03 的版本（當時沒有記下 commit，這是事後比對內容推定的），之後原版的改動都沒有收進來。只有 `caveman-compress` 在 Windows 中文環境會弄壞檔案的問題，2026-12-31 另外修過。最新內容請看原版 [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)。

和原版現況（查到 2026-12-22）的主要差別：

- 原版現在用 `/caveman`、`/ultracave`、`/megacave` 三個指令選模式。下面寫的 lite／full／ultra 和三個 wenyan 等級是舊的分法。
- 原版多了 15 個 skill，這裡沒有。
- 原版從 3.0.0（2026-09-30 發布）起改用 Apache-2.0 授權。這裡的內容來自更早的版本，沿用 MIT。
- 這裡的 `/caveman-stats` 不會運作，因為它需要的 `hooks/` 沒有收進這個 repo。

---

> 話少一點，token 省一點。

讓你的 AI coding agent 改用「原始人模式」講話：**輸出 token 少 65%，技術內容一個字不掉。**

這是 [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) 的**繁體中文在地化版本**。原專案在 2026 年 7 月翻譯時有近 7 萬顆星，是 2026 年最紅的 Claude Code skill 之一。本版把全部 skill 指令、agent 定義與 slash command 翻成繁體中文，並針對中文使用情境重新調整了範例與規則。

簡體中文版請看 [caveman-zh-CN](https://github.com/Hayatelin/caveman-zh-CN)。

---

## 這東西在幹嘛

AI agent 講話很囉唆。「當然可以！我很樂意幫你處理這個問題。你遇到的狀況很可能是因為……」——這些寒暄、鋪陳、免責聲明，每一個字都在燒你的 token 額度，而且沒有傳達任何技術資訊。

caveman 是一個 skill，裝上去之後 agent 會自動拿掉這些贅字，只留下技術實質。程式碼、指令、錯誤訊息一律原樣保留，不做任何壓縮。

### 改造前 / 改造後

| 一般 agent（69 tokens） | caveman agent（19 tokens） |
|---|---|
| 你的 React 元件之所以會重新渲染，很可能是因為你在每一次的 render 週期中都建立了一個新的物件參照。當你把一個 inline 物件當作 prop 傳下去時，React 的淺層比較每次都會認為那是不同的物件，因此觸發重新渲染。我會建議使用 useMemo 來記憶化這個物件。 | 每次 render 產生新物件參照。inline 物件 prop ＝ 新參照 ＝ 重新渲染。用 `useMemo` 包起來。 |
| 當然沒問題！我很樂意協助你。你目前遇到的問題，最可能的原因是你的認證 middleware 沒有正確驗證 token 的過期時間。讓我看一下並提供修正建議。 | auth middleware 有 bug。token 過期檢查用 `<` 而非 `<=`。修正： |

同樣的答案，字數剩三分之一，技術內容零損失。

caveman 不是把 agent 的**腦袋**變小，是把**嘴巴**變小。

---

## 安裝

### Claude Code

**方式一：plugin marketplace（最快）**

```
/plugin marketplace add Hayatelin/caveman-zh-TW
/plugin install caveman-zh-TW@caveman-zh-TW
```

**方式二：手動複製**

```bash
git clone https://github.com/Hayatelin/caveman-zh-TW.git
cp -r caveman-zh-TW/skills/* ~/.claude/skills/
cp -r caveman-zh-TW/commands/* ~/.claude/commands/
cp -r caveman-zh-TW/agents/* ~/.claude/agents/
```

Windows PowerShell：

```powershell
git clone https://github.com/Hayatelin/caveman-zh-TW.git
Copy-Item -Recurse caveman-zh-TW\skills\* $env:USERPROFILE\.claude\skills\
Copy-Item -Recurse caveman-zh-TW\commands\* $env:USERPROFILE\.claude\commands\
Copy-Item -Recurse caveman-zh-TW\agents\* $env:USERPROFILE\.claude\agents\
```

只想裝主 skill、不要周邊工具的話，複製 `skills/caveman/` 這一個資料夾就夠了。

### 其他 agent

| 工具 | 放置位置 |
|---|---|
| Cursor | `.cursor/skills/` |
| Codex | `~/.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| Windsurf | `.windsurf/skills/` |
| GitHub Copilot | `.github/skills/` |
| Cline | `.clinerules/skills/` |

各家 agent 對 skill 的載入路徑偶爾會改，裝完之後問一句「你現在有哪些 skill？」確認一下最保險。

---

## 怎麼用

裝好之後，跟你的 agent 說任何一句觸發語即可：

```
caveman mode
用 caveman
話少一點
省 token
/caveman
```

關掉：說「stop caveman」或「正常模式」。

### 強度等級

```
/caveman lite     # 拿掉贅字，保留完整句子。專業但精簡
/caveman full     # 預設。電報式短句、短同義詞
/caveman ultra    # 極限壓縮。一個詞講得完就不用兩個
```

另外還有三個文言文等級（`wenyan-lite` / `wenyan-full` / `wenyan-ultra`），這是原專案就有的功能，中文使用者用起來特別有感——文言文的壓縮率比白話中文更高。

---

## 附帶的其他 skill

| Skill | 用途 |
|---|---|
| `caveman` | 主 skill，壓縮日常回覆 |
| `caveman-commit` | 產生極簡的 commit 訊息 |
| `caveman-review` | 壓縮 code review 的回饋 |
| `caveman-compress` | 壓縮 memory / context 檔案 |
| `caveman-stats` | 統計省下多少 token（這個 repo 裡不會運作，見最上方說明） |
| `caveman-help` | 說明各項功能 |
| `cavecrew` | 派 subagent 時一併套用壓縮 |

---

## 關於這個繁中版

翻譯的重點不在「把英文換成中文」，而在**讓規則對中文有效**。實際處理的幾件事：

**一、中文範例是新寫的，不是翻譯的。** 原版 Intensity 表格的範例是英文問答，中文使用者看了不知道自己問中文時 agent 會怎麼回。本版在保留英文範例的同時，補上對應的中文範例，各強度等級都有。

**二、保留原文的語言跟隨規則。** 原專案有一條「Preserve user's dominant language」——使用者用什麼語言問，就用什麼語言的 caveman 風格回。這條完整保留，所以你用中文問，得到的是中文的精簡回答，不會被轉成英文。

**三、觸發語中英並存。** frontmatter 的 description 翻成中文，但原本的英文觸發語句（"caveman mode"、"talk like caveman" 等）一字不動保留。你想用哪種語言觸發都可以。

**四、技術內容一律不動。** 程式碼、指令、路徑、API 名稱、錯誤訊息、commit type 關鍵字（feat/fix/...）全部保持原文。翻譯的是給 agent 看的指示，不是給程式看的東西。

**五、「caveman」不翻。** 它是品牌名，也是觸發詞，翻掉反而不能用。

---

## 授權與致謝

MIT License。

- 原專案：[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) © 2026 Julius Brussee — 全部的設計與規則都是他的功勞
- 繁體中文在地化：© 2026 [VictorLin](https://github.com/Hayatelin)

覺得好用的話，請優先去給[原專案](https://github.com/JuliusBrussee/caveman)一顆星。

本 repo 已停止更新。
