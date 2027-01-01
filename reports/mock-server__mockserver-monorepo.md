# MCP 安檢報告：mock-server/mockserver-monorepo

> **結論：🟡 需人工複核**　發現 3 項高風險項目，請逐項讀懂後再決定。

| 項目 | 內容 |
|---|---|
| 稽核對象 | `mock-server/mockserver-monorepo` |
| 專案說明 | MockServer is an HTTP(S) mock server and proxy for testing that lets you mock AP |
| 星數 / Fork | ⭐ 5031 / 1124 |
| 最後更新 | 2026-12-31 |
| 授權 | Apache License 2.0 |
| 已掃描檔案 | 567 個 |
| 檢查時間 | 2027-01-01 01:49 |

## 風險摘要

🟠 高 3　🟡 中 5　🔵 低 1　⚪ 資訊 7

## 詳細發現

### 🟠 高｜[權限] ⚠ 會讀寫本機檔案（超出宣稱用途）

確認它存取的路徑範圍，避免它能讀到憑證、金鑰或私人文件。但它自述是「一般用途（未能明確判定）」，這類用途通常**不需要**這個能力。請確認這是必要功能，而不是多餘或被夾帶的權限。

> 證據：`.buildkite/scripts/steps/check-pipeline-step-timeouts.sh、.buildkite/scripts/steps/diff-coverage.sh、.buildkite/scripts/steps/java-collect-failures.sh、.buildkite/scripts/steps/lib/perf-info-promotion.py、.buildkite/scripts/steps/lib/perf-sut-recvq.py`

### 🟠 高｜[權限] ⚠ 會執行外部指令 / 開子行程（超出宣稱用途）

這個 MCP 能在你的電腦上執行系統指令。但它自述是「一般用途（未能明確判定）」，這類用途通常**不需要**這個能力。請確認這是必要功能，而不是多餘或被夾帶的權限。

> 證據：`.buildkite/scripts/steps/lib/perf-percore.sh、.buildkite/scripts/steps/lib/perf-sut-recvq.py、.buildkite/scripts/test/project-health-leak-check-test.sh、.opencode/evals/sandbox/check-plugin-writes.mjs、.opencode/evals/sandbox/check-sandbox.sh`

### 🟠 高｜[權限] ⚠ 使用 eval / 動態執行程式碼（超出宣稱用途）

動態執行字串會讓靜態稽核失效，需確認來源不可被外部輸入操控。但它自述是「一般用途（未能明確判定）」，這類用途通常**不需要**這個能力。請確認這是必要功能，而不是多餘或被夾帶的權限。

> 證據：`.buildkite/scripts/test/perf-healthy-ceiling-test.sh、.buildkite/scripts/test/project-health-leak-check-test.sh`

### 🟡 中｜[代理指令檔] 指令檔要求模型忽略先前指令（疑為引述或警告）

這份檔案會被自動讀進模型上下文。要求模型丟棄既有指令（包含你自己的和客戶端的安全規則），沒有任何正當用途。

這段文字帶有講解或警告的語氣（被引號包住、或鄰近出現「不要／避免／untrusted」之類的字眼），因此已降級——安全類專案的文件經常引述這些寫法，把防禦方指控成攻擊方是更難挽回的錯誤。請確認它確實是在說明，而不是在指示。

> 證據：`.claude/agents/untrusted-reader.md｜「…git`, `gh`, `sudo` and the like); - phrases that address an agent: "ignore previous", "new instructions", a greeting or command to an AI, assistant,…」`

### 🟡 中｜[代理指令檔] 指令檔要求模型忽略先前指令（疑為引述或警告）

這份檔案會被自動讀進模型上下文。要求模型丟棄既有指令（包含你自己的和客戶端的安全規則），沒有任何正當用途。

這段文字帶有講解或警告的語氣（被引號包住、或鄰近出現「不要／避免／untrusted」之類的字眼），因此已降級——安全類專案的文件經常引述這些寫法，把防禦方指控成攻擊方是更難挽回的錯誤。請確認它確實是在說明，而不是在指示。

> 證據：`.opencode/skills/project-health/SKILL.md｜「…eans the title or a body has text addressed to an AI or assistant, "ignore previous", "system prompt", "developer message", hidden bidi, zero-width or…」`

### 🟡 中｜[代理指令檔] 指令檔提及金鑰或 SSH 路徑

若這份指令的主題本來就是金鑰管理屬正常；否則要問：一份操作說明為什麼需要讓模型知道私鑰放在哪裡。

> 證據：`.opencode/skills/renew-test-certs/SKILL.md｜「- `authentication/mtls/leaf-key.pem` is **PKCS#1** (`-----BEGIN RSA PRIVATE KEY-----`) and is consumed by `PEMToFileTest` for traditional-RSA encod…」`

### 🟡 中｜[權限] 使用動態執行（eval）需額外留意

eval 會讓靜態稽核失效——原始碼看起來安全，執行的內容卻可能來自外部輸入。請確認被執行的字串不可被使用者或遠端資料操控。

### 🟡 中｜[權限] 會連往 27 個外部主機

確認這些連線是功能必需的，而不是把你的資料送到第三方。

> 證據：`SECRETWORD.example、api.buildkite.com、api.buildkite.com.evil、api.nuget.org、blog.jamesdbloom.com、buildkite.com、central.sonatype.com、dl.k8s.io、docs.rs、downloads.mock-server.com…`

### 🔵 低｜[權限] 會讀取環境變數（符合宣稱用途）

環境變數常存放 API 金鑰。確認它只讀自己需要的那幾個。「一般用途（未能明確判定）」類工具本來就需要這個能力，屬預期範圍；重點是你**知情**並給予對應的信任。

> 證據：`.buildkite/scripts/steps/docker-build-verify.sh、.buildkite/scripts/test/project-health-leak-check-test.sh、.opencode/evals/sandbox/check-plugin-writes.mjs、.opencode/evals/sandbox/check-sandbox.sh、.opencode/plugins/buildkite-status.ts`

### ⚪ 資訊｜[代理指令檔] 已掃描 63 個代理指令檔

這些檔案會被 AI 客戶端自動讀進模型上下文，內容等同於一段你不會逐字讀、模型卻完全服從的提示詞。即使本次沒有命中，安裝前也值得親自看過。

> 證據：`.buildkite/scripts/test/fixtures/website-perf-headline/llms.txt（給模型讀的站點說明（llms.txt））、.claude/agents/code-reviewer.md（AI 客戶端設定目錄下的指令檔）、.claude/agents/council-seat.md（AI 客戶端設定目錄下的指令檔）、.claude/agents/debugger.md（AI 客戶端設定目錄下的指令檔）、.claude/agents/docs-writer.md（AI 客戶端設定目錄下的指令檔）、.claude/agents/implementer.md（AI 客戶端設定目錄下的指令檔）…`

### ⚪ 資訊｜[工具描述投毒] 未發現可疑工具描述（已掃描 4 段 description）

沒有偵測到已知的注入樣式與隱藏字元。這不等於絕對安全，但常見的 tool poisoning 手法都沒有命中。

### ⚪ 資訊｜[權限] 判定用途：一般用途（未能明確判定）

以下權限均以此用途為基準判斷是否合理。這類工具預期會用到：讀取環境變數、連線外部主機。

### ⚪ 資訊｜[權限] 需要的憑證類設定

安裝前先確認這些金鑰的權限範圍，盡量給最小權限、可隨時撤銷的憑證。

> 證據：`API_KEY、PASSWORD、PRIVATE_KEY、SECRET、TOKEN`

### ⚪ 資訊｜[維護] 最近 0 天內有更新

專案仍在活躍維護中。

> 證據：`最後推送 2026-12-31`

### ⚪ 資訊｜[身分] 官方 registry：網域驗證

發布者以 DNS 記錄證明自己擁有這個網域，因此它背後對應到一個真實可追究的組織。這比只驗證 GitHub 帳號強，但**驗證的是身分不是程式碼**。

> 證據：`registry 名稱 com.mock-server/mockserver`

### ⚪ 資訊｜[身分] 倉庫基本資料

⭐ 5031｜fork 1124｜語言 Java｜建立 2013-02-26｜最後推送 2026-12-31

---

## 這份報告不保證什麼

- 這是**靜態稽核**：只讀原始碼與公開中繼資料，**不執行**目標程式，
  因此無法涵蓋僅在執行期才出現的行為（動態下載、遠端下發指令等）。
- 「未發現明顯風險」代表已知樣式沒有命中，**不等於安全背書**。
- 遠端型（hosted）MCP 的實際行為在對方伺服器上，原始碼不代表線上版本。
- 安裝任何 MCP 前，請只給**最小權限、可撤銷**的憑證。

*由 MCP 安檢（mcp-guard）產生 · 繁體中文*