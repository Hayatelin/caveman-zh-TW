# 安全性

## Snyk High Risk 評等

`caveman-compress` 因為靜態分析的啟發式規則而被 Snyk 評為 High Risk。本文說明這個 skill 做什麼、不做什麼。

### 什麼觸發了這個評等

1. **使用 subprocess**：當 `ANTHROPIC_API_KEY` 未設定時，skill 會透過 `subprocess.run()` 呼叫 `claude` CLI 作為備援。這個 subprocess 呼叫使用固定的參數陣列——不會發生 shell 字串插值。使用者的檔案內容是走 stdin 傳入，不是當成 shell 參數。

2. **檔案讀寫**：skill 讀取使用者明確指定的那個檔案，壓縮後寫回同一個路徑，並在旁邊存一份 `.original.md` 備份。不會讀寫使用者指定路徑以外的任何檔案。

### 這個 skill 不做的事

- 不把使用者的檔案內容當程式碼執行
- 除了 Anthropic 的 API（透過 SDK 或 CLI）之外，不發任何網路請求
- 不存取使用者提供路徑以外的檔案
- subprocess 呼叫不使用 shell=True，也不做字串插值
- 除了被壓縮的檔案之外，不蒐集也不傳送任何資料

### 認證行為

若 `ANTHROPIC_API_KEY` 有設定，skill 直接使用 Anthropic Python SDK（不開 subprocess）。若未設定，則退回 `claude` CLI，沿用使用者現有的 Claude 桌面版認證。

### 檔案大小限制

超過 500KB 的檔案會在任何 API 呼叫之前就被拒絕。

### 回報安全性漏洞

如果你認為找到了真正的安全性問題，請開一個 GitHub issue 並加上 `security` 標籤。
