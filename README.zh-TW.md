<div align="center">
  <img src="assets/logo.png" alt="DarkReef Browser" width="76" height="76" />
  <h1>DarkReef Browser</h1>
  <p><strong>免註冊、純本機加密的多帳號獨立瀏覽器</strong></p>
  <p>原生 C++ 客製 Chromium 核心 · 零廠商雲端 · 環境獨立 Passkey 與 2FA 密庫 · 全景視窗與無擾背景 · 自有 S3 / R2 / NAS · 本機 API 與 MCP</p>
  <p>
    <a href="README.md">English</a> ·
    <a href="README.zh-CN.md">简体中文</a> ·
    <strong>繁體中文</strong>
  </p>
  <p>
    <a href="https://darkreef.app/zh/">官方網站</a> ·
    <a href="https://darkreef.app/zh/pricing">方案與定價</a> ·
    <a href="https://darkreef.app/zh/docs/">線上文件</a> ·
    <a href="https://github.com/darkreef-app/darkreef-browser/releases">版本下載</a> ·
    <a href="docs/zh-CN/README.md">教學（簡中）</a> ·
    <a href="docs/en/README.md">Guides (EN)</a> ·
    <a href="SECURITY.md">安全說明</a> ·
    <a href="CHANGELOG.md">更新紀錄</a>
  </p>
</div>

---

## 為什麼做純本機指紋瀏覽器

一般指紋瀏覽器強制綁定中心化雲端帳號，將每個環境的 Cookie、密碼與擴充套件資料儲存在廠商伺服器上。一旦廠商服務異常、雲端外洩或帳號受限，手邊所有環境都會隨之停擺。

**DarkReef Browser 將所有環境與金鑰完整留在你自己的硬碟上：**

- **免註冊、零廠商雲端：** 安裝後直接啟動，無需手機或信箱註冊。瀏覽器環境、Cookie、擴充套件狀態、2FA 金鑰與 Passkey 通行金鑰全部僅保存在本機。
- **零行為遙測與可關閉官方公告：** 日常運作向 DarkReef 官方伺服器傳送 `0 位元組` 行為遙測、使用分析、裝置識別碼或心跳資料。用戶端預設每 24 小時最多單向讀取 1 次公開簽章公告（零裝置或身分資料上報）；於 **個人設定 → 本機設定** 關閉 **接收官方重要公告** 後即可達成嚴格 `0 位元組` 背景外連（[SECURITY.md](SECURITY.md)）。
- **C++ 原始碼級客製 Chromium 核心：** 從底層原生合成自洽的 WebGL/WebGPU、音訊、字型度量、Client Hints 與 WebRTC 代理綁定，依代理出口自動對齊對應國家/地區的時區與語系，無 JavaScript 注入竄改痕跡。

| 比較項目 | 傳統雲端指紋瀏覽器 | DarkReef Browser |
| :--- | :--- | :--- |
| **帳號門檻** | 強制註冊登入 | **免註冊**，安裝即用 |
| **Cookie 與擴充套件儲存** | 上傳至廠商雲端伺服器 | **100% 本機硬碟** |
| **廠商伺服器故障影響** | 無法登入或同步卡住 | **零影響**，本機隨時正常開啟視窗 |
| **Passkey 通行金鑰支援** | 退回系統 Windows Hello（綁死主機板且不易攜帶） | **按環境獨立加密接管，支援備份與跨電腦遷移** |
| **快照還原與單號移交** | 依賴廠商雲端分享或手動複製資料夾 | **排程加密快照、`.drfull` 全量匯出與 `.drcap` 單環境獨立密碼膠囊** |
| **跨電腦同步方案** | 經由廠商中心化雲端中轉 | **直傳你自己的 Cloudflare R2 / S3 / WebDAV / NAS** 或內建點對點直連 |
| **背景回傳流量** | 持續心跳與使用遙測 | **`0 位元組`**（可關閉預設 24h 單向簽章公告達成嚴格零外連） |

---

## 核心特色功能

- **原生標題列「小機器人」與畫面掃描 2FA（Free 唯讀 / Solo 與 Pro 完整解鎖）：** 嵌於瀏覽器原生標題列（非網頁外掛、零 DOM 腳本注入），支援一鍵填表、自訂二級分組選單，以及直接從視窗畫面辨識網頁 2FA QR Code 並自動填入 6 位動態碼。
- **環境獨立「Passkey 通行金鑰」（Free 唯讀 / Solo 與 Pro 完整解鎖）：** 在核心底層直接接管主流網站與擴充套件的 Passkey，**不呼叫宿主系統 Windows Hello**；提供「每次確認 / 僅儲存時提示 / 靜默介入」三種模式、多視窗同步一鍵聯動確認，並可隨加密膠囊、全量備份與雲端/遠端通道跨電腦帶走。
- **本機「帳號密庫」與原生 Excel（`.xlsx`）批次管理（Solo 與 Pro）：** 與瀏覽器環境 1:1 對齊管理帳密、2FA、Passkey 與自訂欄位，支援 `.xlsx` 範本批次匯出編輯匯入與 `.drmeta` 加密備份；退回 Free 後既有資料維持唯讀可用。
- **本機加密儲存、加密快照、全量匯出（`.drfull`）與加密膠囊（`.drcap`）（Solo 與 Pro；匯入膠囊永久免費）：** 支援一般免密碼模式與主密碼加密模式（關閉視窗自動加密封存並清除本機明文殘留，可隨時無損還原一般儲存）；內建排程自動快照與精準回滾、一鍵全量匯出（`.drfull`），以及單環境獨立密碼封裝的加密膠囊（`.drcap`，預設連帶該環境密庫與 Passkey 並自動剝離付費代理）。
- **自有雲端硬碟與 NAS 遠端加密保存（Pro 專屬）：** 強制先設本機加密主密碼確保零明文上雲，透過「通用 S3 相容儲存」與「標準 WebDAV」直連你自己的 Cloudflare R2、AWS S3、MinIO 或群暉 Synology / 威聯通 QNAP NAS，支援多機衝突雙快照保護。
- **主力機 + 隨身筆電「遠端雙通道」協同（Pro 專屬 · 1 主 + 1 副）：** 需由 **Pro** 正式授權主力機啟用，內建一鍵網頁登入 Tailscale 即時直連（免裝外部用戶端與虛擬網路卡）搭配自有雲端/NAS 通道（主力機關機亦可用），隨身端支援「保留到本機」與「用完自動清空（退出自動清空本機資料）」雙模式。
- **多視窗跨解析度同步與本機瀏覽器遷移（同步屬 Solo 與 Pro；遷移全方案免費）：** 支援混合 DPI 多螢幕滑鼠鍵盤同步、順序/隨機貼上與全方案本機主流瀏覽器唯讀一鍵遷移。
- **全景視窗、無擾背景與 BYOK AI 智慧回覆（Pro 專屬）：** 一屏即時格線巡檢多開視窗（**全景視窗**），一鍵轉入**無擾背景**減少桌面干擾，隨時一鍵接管或緊急全停；內建 **AI 智慧回覆**預設關閉且 `0` 連線，僅在你填入自有 API Key 或本機模型位址並開啟後直連目標端點，不走環境代理且自動阻斷密碼框及敏感憑證或復原金鑰欄位讀取。
- **不限速本機 REST API 與 7 大 AI 用戶端 MCP 一鍵接入（Pro 專屬）：** 嚴格僅綁定 `127.0.0.1` 回環位址，支援一鍵寫入 **Antigravity、Cursor、Claude Desktop、Claude Code、Codex CLI、DeepSeek、Hermes Agent** 七大用戶端 MCP 設定及 HTTP MCP / n8n 接入，並提供三檔分級金鑰、逐工具權限開關、網域綁定填表、高危彈窗確認護欄與本機稽核紀錄。

---

## 官方教學目錄

> 詳細圖文與步驟教學目前提供 [**简体中文版**](docs/zh-CN/README.md) 與 [**English User Guides**](docs/en/README.md)：

| 教學章節（簡中 / EN） | 內容簡介 |
| :--- | :--- |
| [**快速上手**](docs/zh-CN/getting-started.md) · [EN](docs/en/getting-started.md) | 免註冊安裝啟動、核心下載與離線匯入、代理時區自動對齊、方案與公告開關說明 |
| [**內建「小機器人」與畫面掃 2FA**](docs/zh-CN/built-in-assistant-and-2fa.md) · [EN](docs/en/built-in-assistant-and-2fa.md) | 零網頁注入一鍵填表、自訂二級選單、螢幕直接掃描 2FA QR Code 與多視窗批次掃碼 |
| [**環境獨立「Passkey 通行金鑰」**](docs/zh-CN/passkeys.md) · [EN](docs/en/passkeys.md) | 免 Windows Hello 接管網頁與擴充套件通行金鑰、三種介入模式、多視窗聯動與跨機遷移 |
| [**本機「帳號密庫」與 Excel 批次**](docs/zh-CN/account-vault.md) · [EN](docs/en/account-vault.md) | 環境 1:1 密庫、自訂拖曳欄位、原生 `.xlsx` 範本匯入匯出與 `.drmeta` 加密備份 |
| [**本機加密、快照、全量匯出與膠囊**](docs/zh-CN/local-encryption-and-offline-backup.md) · [EN](docs/en/local-encryption-and-offline-backup.md) | 關閉視窗加密清殘留、排程快照回滾、`.drfull` 全量匯出、`.drcap` 單號加密膠囊 |
| [**自有雲端與 NAS 遠端加密保存**](docs/zh-CN/self-hosted-cloud-and-nas-sync.md) · [EN](docs/en/self-hosted-cloud-and-nas-sync.md) | Cloudflare R2（選通用 S3 相容儲存）、AWS S3、MinIO 與群暉 / 威聯通 WebDAV 設定 |
| [**主力機 + 隨身筆電「遠端雙通道」**](docs/zh-CN/dual-channel-remote-access.md) · [EN](docs/en/dual-channel-remote-access.md) | 內建免網路卡 Tailscale 直連 + 自有雲端雙通道、隨身碼配對撤銷與無痕自動清空 |
| [**多視窗跨螢幕同步與環境遷移**](docs/zh-CN/multi-window-sync-and-migration.md) · [EN](docs/en/multi-window-sync-and-migration.md) | 混合 DPI 多螢幕視窗同步器與本機主流瀏覽器唯讀一鍵遷移 |
| [**全景視窗、無擾背景與 AI 智慧回覆**](docs/zh-CN/live-matrix-and-ai-reply.md) · [EN](docs/en/live-matrix-and-ai-reply.md) | 即時多視窗縮圖巡檢、背景無擾運作、預設關閉的 BYOK / 本機模型 AI 智慧回覆 |
| [**本機 REST API 與 MCP 接入**](docs/zh-CN/local-api-and-mcp.md) · [EN](docs/en/local-api-and-mcp.md) | 回環介面、7 大 AI 用戶端一鍵接入 MCP、三檔分級金鑰與安全護欄 |

---

## 方案與權益對照

DarkReef Browser 提供 **Free / Solo / Pro** 三檔方案，無需註冊帳號。詳細定價請見 [官方網站方案與定價頁](https://darkreef.app/zh/pricing)。

| 功能與額度 | Free 免費版 | Solo 個人版 | Pro 專業版（推薦） |
| :--- | :---: | :---: | :---: |
| **裝置席位與環境容量** | 1 台 · 5 個常駐環境 | 純 1 台主力機（無副機）· `50 / 100 / 200 / 300 / 500`（+5 免費疊加） | 1 台主力機 + 1 台隨身副機 · `50 / 100 / 200 / 300 / 500`（+5 免費疊加） |
| **同時開啟視窗數** | 限 3 窗 | 不限 | 不限 |
| **按需 7 天全功能體驗** | 每機 1 次（`Pro` 權益，禁簽發長期隨身碼） | — | — |
| **原生獨立隔離核心 / 代理防洩漏 / 瀏覽器唯讀遷移** | ✓ | ✓ | ✓ |
| **匯入他人 `.drcap` 單環境加密膠囊** | ✓（永久免費） | ✓ | ✓ |
| **跨解析度 / 混合 DPI 多視窗同步** | — | ✓ | ✓ |
| **本機主密碼加密 / 排程快照 / `.drfull` / 匯出 `.drcap`** | — | ✓ | ✓ |
| **帳號密庫完整讀寫 / 小機器人 / 2FA / Passkey / `.xlsx` / MV3 持久化** | 既有資料唯讀可用 | ✓ | ✓ |
| **自有雲端與 NAS 遠端加密保存（R2 / S3 / WebDAV）** | — | — | ✓ |
| **主力機 + 隨身本遠端雙通道（1 主 + 1 副）** | — | — | ✓ |
| **全景視窗與無擾背景** | — | — | ✓ |
| **BYOK / 本機模型 AI 智慧回覆（預設關閉 0 連線）** | — | — | ✓ |
| **不限速本機 REST API 與 7 大 AI 用戶端 MCP** | — | — | ✓ |

- **到期不鎖資料與 7 天緊急寬限：** 付費到期前 `≤ 3 天` 頂欄溫和提醒；每台已綁定裝置各享 **1 次 7 天緊急寬限**（嚴格繼承原付費方案與容量，重裝繼承已用狀態，停用購新卡進入新週期可再享 1 次）。到期後自選保留 **5 個常駐免費環境**，其餘環境本機休眠保護、絕不鎖死或刪毀，隨時可解密匯出。
- **永久買斷與免費安全修補：** 永久買斷含 **1 年**主程式與核心更新；滿 1 年不續更，已裝版本與全部已購功能**永久照常可用、不催不鎖**；**官方發布的嚴重安全修補版本，舊版本仍可免費升級**。一般新功能與大版本核心可自次年起按年付半價自願續購 1 年更新權。

---

## 取得軟體與校驗說明

- **最新正式版下載：** 請前往 [官方網站 (darkreef.app/zh/)](https://darkreef.app/zh/) 或本倉庫 [GitHub Releases](https://github.com/darkreef-app/darkreef-browser/releases) 下載最新簽章安裝包與離線核心包。
- **方案與定價：** [darkreef.app/zh/pricing](https://darkreef.app/zh/pricing)
- **版本更新與 `SHA-256` 校驗值：** 各正式版本的更新明細與官方校驗碼均公示於 [CHANGELOG.md](CHANGELOG.md) 及對應 Release 頁面。

---

## 常見問題

**DarkReef Browser 免費嗎？需要註冊帳號嗎？**  
無需手機或信箱註冊，安裝後即可永久免費使用 **Free** 方案（1 台 / 5 個環境 / 限同開 3 窗）並享每機 1 次 7 天 `Pro` 級體驗。付費 **Solo 個人版與 Pro 專業版授權**均提供 `50 / 100 / 200 / 300 / 500` 檔位（自動疊加 5 個免費環境），詳見 [官方網站方案頁](https://darkreef.app/zh/pricing)。

**永久買斷滿一年不續更，遇到嚴重安全漏洞怎麼辦？**  
**舊版本同樣可免費升級官方安全修補。** 一般新功能與大版本核心升級按需自願續更；但如果官方發布了標註為「安全修補」的修復版本，即便您的 1 年更新期已過，仍可在用戶端 **DR 選單 → 檢查更新** 中直接免費下載升級，無需額外續費。若保持開啟 **個人設定 → 本機設定 → 接收官方重要公告**（預設開啟、零身分資料上報），發布重要安全修補時也會第一時間於頂欄收到溫和提示。

**我的環境、Cookie、2FA 與 Passkey 儲存在哪裡？**  
全部儲存在你自己的本機磁碟，DarkReef 不設廠商使用者雲端。若啟用遠端備份或跨機協同，資料皆先在本機以你的主密碼加密後，直傳你自己的 S3 / R2 儲存桶、WebDAV / NAS 或直連節點。

**軟體日常會在背景連網回傳資料嗎？**  
日常 `0 位元組` 行為遙測、使用分析、裝置識別碼或心跳上報。用戶端預設每 24 小時最多單向讀取 1 次公開簽章官方公告（零裝置或身分資料上報）；於 **個人設定 → 本機設定** 關閉 **接收官方重要公告** 後達成嚴格 `0 位元組` 背景外連。

**在 DarkReef 建立的 Passkey 通行金鑰，換電腦或單獨移交單一環境時能帶走嗎？**  
可以。通行金鑰加密保存在各環境自己的密庫中而非綁死單一電腦主機板 Windows Hello，無論是匯出單一環境的 `.drcap` 加密膠囊、`.drmeta` / `.drfull` 加密備份，或透過自有雲端/NAS 與隨身端同步恢復至新電腦，皆可直接使用。

**如何連接 Cloudflare R2 儲存桶進行遠端備份？**  
在 **Pro** 方案下，於「同步磁碟管理 ➔ 設定雲端 / NAS 遠端同步」的「同步協定」下拉選單選擇「通用 S3 相容儲存」，填入 R2 S3 Endpoint（`https://<帳戶ID>.r2.cloudflarestorage.com`）、Region 填 `auto` 並貼上 R2 API 讀寫權杖即可（詳見 [Cloudflare R2 設定教學](docs/zh-CN/self-hosted-cloud-and-nas-sync.md)）。

**支援哪些作業系統與介面語言？**  
目前支援 **Windows 10 與 Windows 11（64 位元 x64）**，首次安裝啟動會依系統語系自動適配中文或英文介面，亦可隨時於軟體內切換。

---

## 倉庫說明與連結

DarkReef Browser 為提供永久免費方案的閉源商業桌面軟體。本倉庫為官方公開文件與問題回報中心，提供使用教學、版本更新與 `SHA-256` 校驗碼（[CHANGELOG.md](CHANGELOG.md)）、安全架構邊界（[SECURITY.md](SECURITY.md)）及第三方開源元件聲明（[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)）。

- **官方網站：** [https://darkreef.app/zh/](https://darkreef.app/zh/)
- **問題回報與建議：** [建立 Issue](https://github.com/darkreef-app/darkreef-browser/issues/new/choose)
- **法律條款：** [服務條款](https://darkreef.app/zh/terms) · [隱私政策](https://darkreef.app/zh/privacy) · [14 天退款政策](https://darkreef.app/zh/refund)
- **安全聯絡：** `security@darkreef.app`
