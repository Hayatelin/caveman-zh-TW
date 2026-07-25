---
name: caveman-stats
description: >
  顯示目前 session 的實際 token 用量與估算節省量。
  直接讀 Claude Code 的 session log——不是 AI 估的。
  輸入 /caveman-stats 時觸發。輸出由 mode-tracker hook 注入；
  模型本身不計算這些數字。
---

這個 skill 由 `hooks/caveman-stats.js` 提供（在 `/caveman-stats` 時由 `hooks/caveman-mode-tracker.js` 讀取）。這個 skill 觸發時模型不需要做任何事——hook 會回傳 `decision: "block"`，並把格式化好的統計資料當作 reason。使用者會立刻看到數字。
