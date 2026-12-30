# MCP 安檢報告：HeyPuter/puter

> **結論：🟡 需人工複核**　發現 2 項高風險項目，請逐項讀懂後再決定。

| 項目 | 內容 |
|---|---|
| 稽核對象 | `HeyPuter/puter` |
| 專案說明 | 🌐 The Internet Computer! Free, Open-Source, and Self-Hostable. |
| 星數 / Fork | ⭐ 44493 / 4178 |
| 最後更新 | 2026-12-29 |
| 授權 | GNU Affero General Public License v3.0 |
| npm 套件 | `puter.com` |
| 已掃描檔案 | 409 個 |
| 檢查時間 | 2026-12-30 01:46 |

## 風險摘要

🟠 高 2　🟡 中 3　🔵 低 4　⚪ 資訊 7

## 詳細發現

### 🟠 高｜[供應鏈] npm 套件標示的倉庫與實際來源不一致

套件明確指向的 repo 跟我們稽核的這個不是同一個。這可能是改名／monorepo，也可能是仿冒（typosquatting），需人工確認。

> 證據：`npm repository=git+https://github.com/dragonknftcommunity/puter-tea.git｜稽核對象=HeyPuter/puter`

### 🟠 高｜[權限] ⚠ 使用 eval / 動態執行程式碼（超出宣稱用途）

動態執行字串會讓靜態稽核失效，需確認來源不可被外部輸入操控。但它自述是「程式碼／版控工具」，這類用途通常**不需要**這個能力。請確認這是必要功能，而不是多餘或被夾帶的權限。

> 證據：`src/backend/clients/redis/RedisClient.test.ts、src/backend/core/http/middleware/privateAppGate.test.ts、src/backend/core/http/middleware/puterSite.ts`

### 🟡 中｜[供應鏈] 安裝時會自動執行腳本：prepare

npm/pnpm 安裝過程就會執行這段指令——你還沒使用它，程式碼已經跑過一次了。這是供應鏈投毒最常見的落點，務必逐字讀懂它在做什麼。

> 證據：`"prepare": "husky"`

### 🟡 中｜[權限] 使用動態執行（eval）需額外留意

eval 會讓靜態稽核失效——原始碼看起來安全，執行的內容卻可能來自外部輸入。請確認被執行的字串不可被使用者或遠端資料操控。

### 🟡 中｜[權限] 會連往 125 個外部主機

確認這些連線是功能必需的，而不是把你的資料送到第三方。

> 證據：`Puter.example、SUB.app.puter.localhost、a.notes.example.test、a.sheets.example.test、a.test、accounts.google.com、ace-app.test、an-app.puter.site、anything.test、api.anthropic.com…`

### 🔵 低｜[供應鏈] 有 30 個依賴未鎖定版本

依賴用浮動版號，代表未來自動拉到的新版可能與你稽核過的內容不同。

> 證據：`@aws-sdk/client-s3@^3.1020.0、@aws-sdk/s3-request-presigner@^3.1028.0、javascript-time-ago@^2.5.11、miniflare@^4.20260617.1、open@^10.1.0、sharp@^0.35.5…`

### 🔵 低｜[權限] 會讀取環境變數（符合宣稱用途）

環境變數常存放 API 金鑰。確認它只讀自己需要的那幾個。「程式碼／版控工具」類工具本來就需要這個能力，屬預期範圍；重點是你**知情**並給予對應的信任。

> 證據：`extensions/devWatcher.test.ts、extensions/devWatcher.ts、src/backend/benchUtil.ts、src/backend/clients/database/PostgresDatabaseClient.integration.test.ts、src/backend/clients/database/migrationRunner.mysql.test.ts`

### 🔵 低｜[權限] 會執行外部指令 / 開子行程（符合宣稱用途）

這個 MCP 能在你的電腦上執行系統指令。「程式碼／版控工具」類工具本來就需要這個能力，屬預期範圍；重點是你**知情**並給予對應的信任。

> 證據：`extensions/devWatcher.ts`

### 🔵 低｜[權限] 會讀寫本機檔案（符合宣稱用途）

確認它存取的路徑範圍，避免它能讀到憑證、金鑰或私人文件。「程式碼／版控工具」類工具本來就需要這個能力，屬預期範圍；重點是你**知情**並給予對應的信任。

> 證據：`src/backend/clients/database/migrationRunner.test.ts、src/backend/clients/s3/S3Client.ts、src/backend/controllers/apps/AppController.test.ts、src/backend/core/http/middleware/rateLimit.test.js`

### ⚪ 資訊｜[代理指令檔] 已掃描 2 個代理指令檔

這些檔案會被 AI 客戶端自動讀進模型上下文，內容等同於一段你不會逐字讀、模型卻完全服從的提示詞。即使本次沒有命中，安裝前也值得親自看過。

> 證據：`AGENTS.md（Agent 指令（AGENTS.md 慣例））、CLAUDE.md（Claude Code 專案指令（CLAUDE.md））`

### ⚪ 資訊｜[工具描述投毒] 未發現可疑工具描述（已掃描 10 段 description）

沒有偵測到已知的注入樣式與隱藏字元。這不等於絕對安全，但常見的 tool poisoning 手法都沒有命中。

### ⚪ 資訊｜[權限] 判定用途：程式碼／版控工具

以下權限均以此用途為基準判斷是否合理。這類工具預期會用到：讀取環境變數、執行外部指令、讀寫本機檔案、連線外部主機。

### ⚪ 資訊｜[權限] 需要的憑證類設定

安裝前先確認這些金鑰的權限範圍，盡量給最小權限、可隨時撤銷的憑證。

> 證據：`API_KEY、PASSWORD、PRIVATE_KEY、SECRET、TOKEN`

### ⚪ 資訊｜[維護] 最近 0 天內有更新

專案仍在活躍維護中。

> 證據：`最後推送 2026-12-29`

### ⚪ 資訊｜[身分] 官方 registry：網域驗證

發布者以 DNS 記錄證明自己擁有這個網域，因此它背後對應到一個真實可追究的組織。這比只驗證 GitHub 帳號強，但**驗證的是身分不是程式碼**。

> 證據：`registry 名稱 com.puter/mcp-server`

### ⚪ 資訊｜[身分] 倉庫基本資料

⭐ 44493｜fork 4178｜語言 TypeScript｜建立 2024-03-03｜最後推送 2026-12-29

---

## 這份報告不保證什麼

- 這是**靜態稽核**：只讀原始碼與公開中繼資料，**不執行**目標程式，
  因此無法涵蓋僅在執行期才出現的行為（動態下載、遠端下發指令等）。
- 「未發現明顯風險」代表已知樣式沒有命中，**不等於安全背書**。
- 遠端型（hosted）MCP 的實際行為在對方伺服器上，原始碼不代表線上版本。
- 安裝任何 MCP 前，請只給**最小權限、可撤銷**的憑證。

*由 MCP 安檢（mcp-guard）產生 · 繁體中文*