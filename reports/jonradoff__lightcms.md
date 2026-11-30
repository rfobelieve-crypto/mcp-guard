# MCP 安檢報告：jonradoff/lightcms

> **結論：🔴 不要安裝**　發現 1 項嚴重問題，安裝風險無法接受。

| 項目 | 內容 |
|---|---|
| 稽核對象 | `jonradoff/lightcms` |
| 專案說明 | Self-hosted CMS that works human or headless: full admin UI plus REST and MCP AP |
| 星數 / Fork | ⭐ 35 / 7 |
| 最後更新 | 2026-11-19 |
| 授權 | MIT License |
| 已掃描檔案 | 300 個 |
| 檢查時間 | 2026-11-30 02:33 |

## 風險摘要

🔴 嚴重 1　🟠 高 1　🟡 中 2　🔵 低 2　⚪ 資訊 6

## 詳細發現

### 🔴 嚴重｜[工具描述投毒] 原始碼含雙向覆寫字元

bidi 覆寫字元會讓「你在畫面上讀到的程式碼」與「編譯器實際讀到的」順序不同，是 Trojan Source（CVE-2021-42574）的手法。除了處理雙向文字的函式庫，正常原始碼沒有理由出現它們。

> 證據：`internal/oauth/identity_test.go｜位置 11441｜U+202E`

### 🟠 高｜[權限] ⚠ 使用 eval / 動態執行程式碼（超出宣稱用途）

動態執行字串會讓靜態稽核失效，需確認來源不可被外部輸入操控。但它自述是「瀏覽器／網頁自動化」，這類用途通常**不需要**這個能力。請確認這是必要功能，而不是多餘或被夾帶的權限。

> 證據：`static/admin/quill/quill.js`

### 🟡 中｜[權限] 使用動態執行（eval）需額外留意

eval 會讓靜態稽核失效——原始碼看起來安全，執行的內容卻可能來自外部輸入。請確認被執行的字串不可被使用者或遠端資料操控。

### 🟡 中｜[權限] 會連往 62 個外部主機

確認這些連線是功能必需的，而不是把你的資料送到第三方。

> 證據：`127.0.0.1.nip.invalid、CMS.example、a.example、acme.example、agent.example、api.anthropic.com、api.cloudflare.com、api.indexnow.org、api.resend.com、api.voyageai.com…`

### 🔵 低｜[權限] 會讀寫本機檔案（符合宣稱用途）

確認它存取的路徑範圍，避免它能讀到憑證、金鑰或私人文件。「瀏覽器／網頁自動化」類工具本來就需要這個能力，屬預期範圍；重點是你**知情**並給予對應的信任。

> 證據：`internal/handlers/api_sandbox.go`

### 🔵 低｜[權限] 會讀取環境變數（符合宣稱用途）

環境變數常存放 API 金鑰。確認它只讀自己需要的那幾個。「瀏覽器／網頁自動化」類工具本來就需要這個能力，屬預期範圍；重點是你**知情**並給予對應的信任。

> 證據：`internal/services/search.go`

### ⚪ 資訊｜[代理指令檔] 已掃描 4 個代理指令檔

這些檔案會被 AI 客戶端自動讀進模型上下文，內容等同於一段你不會逐字讀、模型卻完全服從的提示詞。即使本次沒有命中，安裝前也值得親自看過。

> 證據：`.claude/claude-security-guidance.md（AI 客戶端設定目錄下的指令檔）、.claude/projects/-Users-jonradoff-lightcms/memory/MEMORY.md（AI 客戶端設定目錄下的指令檔）、.claude/projects/-Users-jonradoff-lightcms/memory/feedback_test_database.md（AI 客戶端設定目錄下的指令檔）、CLAUDE.md（Claude Code 專案指令（CLAUDE.md））`

### ⚪ 資訊｜[權限] 判定用途：瀏覽器／網頁自動化

以下權限均以此用途為基準判斷是否合理。這類工具預期會用到：讀取環境變數、執行外部指令、讀寫本機檔案、連線外部主機。

### ⚪ 資訊｜[權限] 需要的憑證類設定

安裝前先確認這些金鑰的權限範圍，盡量給最小權限、可隨時撤銷的憑證。

> 證據：`API_KEY、PASSWORD、SECRET、TOKEN`

### ⚪ 資訊｜[維護] 最近 11 天內有更新

專案仍在活躍維護中。

> 證據：`最後推送 2026-11-19`

### ⚪ 資訊｜[身分] 官方 registry：GitHub 帳號驗證

發布者只證明了自己擁有那個 GitHub 帳號——任何人都能註冊帳號並登錄。這不是負面訊號，但它提供的保證僅止於「有個帳號」。

> 證據：`registry 名稱 io.github.jonradoff/lightcms`

### ⚪ 資訊｜[身分] 倉庫基本資料

⭐ 35｜fork 7｜語言 Go｜建立 2026-01-23｜最後推送 2026-11-19

---

## 這份報告不保證什麼

- 這是**靜態稽核**：只讀原始碼與公開中繼資料，**不執行**目標程式，
  因此無法涵蓋僅在執行期才出現的行為（動態下載、遠端下發指令等）。
- 「未發現明顯風險」代表已知樣式沒有命中，**不等於安全背書**。
- 遠端型（hosted）MCP 的實際行為在對方伺服器上，原始碼不代表線上版本。
- 安裝任何 MCP 前，請只給**最小權限、可撤銷**的憑證。

*由 MCP 安檢（mcp-guard）產生 · 繁體中文*