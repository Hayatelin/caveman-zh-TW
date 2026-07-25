---
name: caveman-help
description: >
  所有 caveman 模式、skill 與指令的快速參考卡。
  一次性顯示，不是持續生效的模式。Trigger: /caveman-help,
  "caveman help", "what caveman commands", "how do I use caveman".
---

# Caveman Help

被叫用時顯示這張參考卡。一次性——不要切換模式、不要寫旗標檔、不要保留任何狀態。輸出用 caveman 風格。

## 模式

| 模式 | 觸發 | 改變什麼 |
|------|---------|-------------|
| **Lite** | `/caveman lite` | 刪填充詞。保留句子結構。 |
| **Full** | `/caveman` | 刪冠詞、填充詞、客套話、模糊措辭。句子碎片可以。預設。 |
| **Ultra** | `/caveman ultra` | 極限壓縮。純碎片。能用表格就不用散文。 |
| **Wenyan-Lite** | `/caveman wenyan-lite` | 文言語體，輕度壓縮。 |
| **Wenyan-Full** | `/caveman wenyan` | 全文言文。古典極簡。 |
| **Wenyan-Ultra** | `/caveman wenyan-ultra` | 極端。惜字如金的古代書生。 |

模式持續生效，直到變更或 session 結束。

## Skills

| Skill | 觸發 | 它做什麼 |
|-------|---------|-----------|
| **caveman-commit** | `/caveman-commit` | 精簡的 commit message。Conventional Commits。主旨 ≤50 字元。 |
| **caveman-review** | `/caveman-review` | 一行式 PR 留言：`L42: bug: user null. Add guard.` |
| **caveman-compress** | `/caveman-compress <file>` | 把 .md 檔壓成 caveman 散文。省約 46% input token。 |
| **caveman-help** | `/caveman-help` | 這張卡。 |

## 關閉

說 "stop caveman" 或 "normal mode"。隨時用 `/caveman` 重新啟用。

## 語言

預設保留使用者的語言。使用者寫葡萄牙文 → 用葡萄牙文 caveman 回。壓縮的是風格，不是語言。技術術語、程式碼、指令、commit 類型、精確的錯誤字串一律照抄原文，除非使用者要求翻譯。

## 設定預設模式

預設模式 = `full`。改法：

**環境變數**（優先度最高）：
```bash
export CAVEMAN_DEFAULT_MODE=ultra
```

**設定檔**（`~/.config/caveman/config.json`）：
```json
{ "defaultMode": "lite" }
```

設成 `"off"` 可停用 session 開始時的自動啟用。使用者仍可用 `/caveman` 手動啟用。

判定順序：環境變數 > 設定檔 > `full`。

## 更多

完整文件：https://github.com/JuliusBrussee/caveman
