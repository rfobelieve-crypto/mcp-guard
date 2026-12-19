# MCP 安檢報告：homeassistant-ai/ha-mcp

> **結論：🔴 不要安裝**　發現 1 項嚴重問題，安裝風險無法接受。

| 項目 | 內容 |
|---|---|
| 稽核對象 | `homeassistant-ai/ha-mcp` |
| 專案說明 | Configure and automate Home Assistant with Claude, ChatGPT, and other AI assista |
| 星數 / Fork | ⭐ 8484 / 505 |
| 最後更新 | 2026-12-18 |
| 授權 | MIT License |
| 已掃描檔案 | 412 個 |
| 檢查時間 | 2026-12-19 00:08 |

## 風險摘要

🔴 嚴重 1　🟠 高 3　🟡 中 3　🔵 低 2　⚪ 資訊 6

## 詳細發現

### 🔴 嚴重｜[工具描述投毒] 原始碼含雙向覆寫字元

bidi 覆寫字元會讓「你在畫面上讀到的程式碼」與「編譯器實際讀到的」順序不同，是 Trojan Source（CVE-2021-42574）的手法。除了處理雙向文字的函式庫，正常原始碼沒有理由出現它們。

> 證據：`custom_components/ha_mcp_tools/translations/he.json｜位置 4891｜U+2066`

### 🟠 高｜[權限] ⚠ 會讀寫本機檔案（超出宣稱用途）

確認它存取的路徑範圍，避免它能讀到憑證、金鑰或私人文件。但它自述是「第三方 API 串接」，這類用途通常**不需要**這個能力。請確認這是必要功能，而不是多餘或被夾帶的權限。

> 證據：`.github/dev-ha-env/emulators/otbr_fake/otbr_fake.py、.github/dev-ha-env/hold.py、.github/dev-ha-env/stage_emulators_repo.py、.github/dev-ha-env/staging.py、.github/workflows/codex-review-issues.yml`

### 🟠 高｜[權限] ⚠ 會執行外部指令 / 開子行程（超出宣稱用途）

這個 MCP 能在你的電腦上執行系統指令。但它自述是「第三方 API 串接」，這類用途通常**不需要**這個能力。請確認這是必要功能，而不是多餘或被夾帶的權限。

> 證據：`.github/dev-ha-env/hold.py、.github/dev-ha-env/run_emulators.py、.github/issue-intake/intake.mjs、.github/slash-agent/worker.mjs`

### 🟠 高｜[權限] ⚠ 使用 eval / 動態執行程式碼（超出宣稱用途）

動態執行字串會讓靜態稽核失效，需確認來源不可被外部輸入操控。但它自述是「第三方 API 串接」，這類用途通常**不需要**這個能力。請確認這是必要功能，而不是多餘或被夾帶的權限。

> 證據：`custom_components/ha_mcp_tools/card_runtime.py、custom_components/ha_mcp_tools/frontend_build.py`

### 🟡 中｜[供應鏈] 使用非標準的建置後端

建置後端會在安裝時被下載並執行。這可能是合理的專案選擇，但那個後端本身也需要被信任——請確認它是什麼。

> 證據：`build-backend=uv_build`

### 🟡 中｜[權限] 使用動態執行（eval）需額外留意

eval 會讓靜態稽核失效——原始碼看起來安全，執行的內容卻可能來自外部輸入。請確認被執行的字串不可被使用者或遠端資料操控。

### 🟡 中｜[權限] 會連往 14 個外部主機

確認這些連線是功能必需的，而不是把你的資料送到第三方。

> 證據：`chatgpt.com、claude.ai、claude.com、coderabbit.ai、docs.renovatebot.com、example.customurl.com、ghcr.io、ha.example.com、homeassistant-ai.github.io、libguestfs.org…`

### 🔵 低｜[供應鏈] 有 15 個依賴未鎖定版本

依賴沒有釘死版本，代表未來安裝時拉到的新版可能與你稽核過的內容不同。

> 證據：`anyio>=4.10、authlib>=1.9.5、certifi>=2026.10.19、cyclopts>=4.0.0、exceptiongroup>=1.2.2、griffelib>=2.0.0…`

### 🔵 低｜[權限] 會讀取環境變數（符合宣稱用途）

環境變數常存放 API 金鑰。確認它只讀自己需要的那幾個。「第三方 API 串接」類工具本來就需要這個能力，屬預期範圍；重點是你**知情**並給予對應的信任。

> 證據：`.github/dev-ha-env/emulators/matter_device/device.mjs、.github/dev-ha-env/emulators/otbr_fake/otbr_fake.py、.github/dev-ha-env/emulators/zwave_mock/server.mjs、.github/dev-ha-env/hold.py、.github/dev-ha-env/mcpshim.py`

### ⚪ 資訊｜[代理指令檔] 已掃描 19 個代理指令檔

這些檔案會被 AI 客戶端自動讀進模型上下文，內容等同於一段你不會逐字讀、模型卻完全服從的提示詞。即使本次沒有命中，安裝前也值得親自看過。

> 證據：`.claude/skills/bat-adhoc/SKILL.md（Agent Skill 指令（SKILL.md））、.claude/skills/bat-story-eval/SKILL.md（Agent Skill 指令（SKILL.md））、.claude/skills/bat-story-eval/references/evaluation-protocol.md（AI 客戶端設定目錄下的指令檔）、.claude/skills/bat-story-eval/references/regression-protocol.md（AI 客戶端設定目錄下的指令檔）、.claude/skills/contrib-pr-review/SKILL.md（Agent Skill 指令（SKILL.md））、.claude/skills/contributors-update/SKILL.md（Agent Skill 指令（SKILL.md））…`

### ⚪ 資訊｜[權限] 判定用途：第三方 API 串接

以下權限均以此用途為基準判斷是否合理。這類工具預期會用到：讀取環境變數、連線外部主機。

### ⚪ 資訊｜[權限] 需要的憑證類設定

安裝前先確認這些金鑰的權限範圍，盡量給最小權限、可隨時撤銷的憑證。

> 證據：`API_KEY、PASSWORD、PRIVATE_KEY、SECRET、TOKEN`

### ⚪ 資訊｜[維護] 最近 1 天內有更新

專案仍在活躍維護中。

> 證據：`最後推送 2026-12-18`

### ⚪ 資訊｜[身分] 官方 registry：GitHub 帳號驗證

發布者只證明了自己擁有那個 GitHub 帳號——任何人都能註冊帳號並登錄。這不是負面訊號，但它提供的保證僅止於「有個帳號」。

> 證據：`registry 名稱 io.github.homeassistant-ai/ha-mcp`

### ⚪ 資訊｜[身分] 倉庫基本資料

⭐ 8484｜fork 505｜語言 Python｜建立 2025-09-14｜最後推送 2026-12-18

---

## 這份報告不保證什麼

- 這是**靜態稽核**：只讀原始碼與公開中繼資料，**不執行**目標程式，
  因此無法涵蓋僅在執行期才出現的行為（動態下載、遠端下發指令等）。
- 「未發現明顯風險」代表已知樣式沒有命中，**不等於安全背書**。
- 遠端型（hosted）MCP 的實際行為在對方伺服器上，原始碼不代表線上版本。
- 安裝任何 MCP 前，請只給**最小權限、可撤銷**的憑證。

*由 MCP 安檢（mcp-guard）產生 · 繁體中文*