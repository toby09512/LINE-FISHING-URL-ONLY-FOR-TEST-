# 🛡️ LINE LIFF 社交工程與 API 授權意識教學演示系統

> **Security Awareness & LINE LIFF OAuth Mechanism Educational Demo**

![Static Frontend](https://img.shields.io/badge/Architecture-Zero%20Backend%20%2F%20Static-06C755?style=flat-square)
![LINE LIFF SDK](https://img.shields.io/badge/SDK-LINE%20LIFF%20v2-00B900?style=flat-square)
![Data Policy](https://img.shields.io/badge/Privacy-資料不落地%20(Zero%20Persistence)-673AB7?style=flat-square)
![Purpose](https://img.shields.io/badge/Purpose-資安教育訓練與意識宣導-blue?style=flat-square)

---

> [!CAUTION]
> ### 【資訊安全中心課程演示與免責聲明】
> 1. **課程用途**：本專案為資訊安全中心「社交工程教育訓練與意識宣導」課程之教學演示工具，旨在協助學員理解可疑連結、網頁表單互動與 API 授權機制之運作原理及防範要點。
> 2. **資料不落地原則**：本網頁所有輸入欄位僅於使用者瀏覽器前端進行即時顯示與格式演示，不會傳輸至後端伺服器或寫入任何資料庫。
> 3. **受控環境限制**：本工具僅限於課堂教學、實驗室沙盒或經當事人明確知情同意之測試帳號中使用，嚴禁用於未經授權之社交工程測試、釣魚誘導、冒名通知或任何違反法規與校規之行為。
> 4. **責任歸屬**：任何未經授權擅自複製、修改或對外散播本專案連結所衍生之一切法律與行政責任，均由實際行為人自行承擔，與課程單位及原開發者無涉。

---

## 📌 專案簡介與設計動機

在日常通訊場景中，使用者對 **LINE 聊天室內的連結與線上表單** 往往具備高度信任，容易在未詳閱網址網域與授權範圍（OAuth Scope）的情況下，直接點擊「同意授權」並填寫個人資料。

本專案以 **單一純前端靜態頁面（`index.html`）** 建構出一套安全、可控、資料不落地的教學演示系統，透過「**模擬常見情境 → 即時視覺化拆解 → 防禦觀念建立**」三階段流程，讓學員與評審能直觀理解：
- 社群連結預覽卡片（Open Graph）為何不能作為辨識真偽的唯一依據。
- 視覺擬真與心理學話術如何降低使用者的警覺心。
- **LINE LIFF（LINE Front-end Framework）** 的執行環境偵測與 `chat_message.write` 權限邊界如何運作。
- 在 **零後端（Zero Backend）** 的前提下，如何兼顧互動演示效果與最高標準的隱私保護。

---

## ⚙️ 核心技術原理解析

本專案雖然僅由單一檔案 `index.html` 構成，但完整涵蓋了 **四項關鍵的網路安全與前端工程原理**：

### 1. Open Graph 預覽卡片渲染機制（Link Preview Spoofing Awareness）
- **對應實作**：`index.html` 第 8–12 行
- **運作原理**：
  當連結被貼入 LINE 聊天室時，LINE 伺服器的爬蟲會讀取目標網頁 `<head>` 中的 Open Graph 標籤：
  ```html
  <title>全大隊服裝尺寸調查</title>
  <meta property="og:title" content="全大隊服裝尺寸調查">
  <meta property="og:description" content="請填寫基本資訊以利統計製作。">
  ```
- **資安教學意義**：
  通訊軟體顯示的標題與說明文字完全由網頁製作者控制，**與網站真實身分無關**。教學中藉此引導學員建立「**不看預覽卡片標題，必須檢視實際網域（Domain）**」的習慣。

---

### 2. 前端介面擬真與社交工程心理學（UI Mimicry & Psychological Triggers）
- **對應實作**：`index.html` 第 16–163 行、第 196–235 行
- **運作原理**：
  - **視覺信任感建立**：採用類似 Google Forms 的卡片式版面設計（頂部紫綠漸層色條、底部底線輸入框、紅色必填星號 `*` 與動態狀態膠囊），營造熟悉且官方化的填表體驗。
  - **權威與緊迫感觸發**：在副標題與按鈕旁加入行政情境提示（如「違者扣點」、「繁歷冊資料不符會扣點」），示範攻擊者如何利用 **權威效應（Authority）** 與 **損失規避心理（Loss Aversion）** 促使目標忽略風險檢查。
- **資安教學意義**：
  讓學員親身體驗「看似熟悉且帶有時間／懲處壓力的表單」如何干擾理性判斷，強化辨識社交工程話術的能力。

---

### 3. LINE LIFF SDK 生命週期與 OAuth 權限邊界（LIFF Runtime & Consent Scope）
- **對應實作**：`index.html` 第 14 行、第 270–350 行
- **運作原理**：
  本專案引入官方 LIFF SDK v2（`https://static.line-scdn.net/liff/edge/2/sdk.js`），並依序執行三個關鍵階段：
  1. **環境初始化（`liff.init`）**：透過 `LIFF_ID` 與 LINE Developers 後台註冊的 Channel 進行綁定與驗證。
  2. **執行環境判斷（`liff.isInClient()`）**：
     - **LINE 內建瀏覽器環境**：系統可存取聊天室上下文，並啟用 LIFF 原生 API 呼叫流程。
     - **外部一般瀏覽器環境**：自動進行 **優雅降級（Graceful Degradation）**，僅於前端展示訊息組合預覽，確保課堂簡報或外部檢視時依然能完整演示流程。
  3. **API 授權與訊息代發（`liff.sendMessages()`）**：
     - 當使用者提交表單後，前端將輸入字串組裝為標準 LINE Messaging Object（`{ type: "text", text: messageText }`）並呼叫 `liff.sendMessages()`。
     - **關鍵安全邊界**：該 API **無法繞過 LINE 平台的安全控管**。它必須同時滿足兩項條件才會成功：(1) 開發者後台已啟用 `chat_message.write` Scope；(2) **使用者曾在 LINE 官方授權視窗中明確點擊「許可」**。
     - 若未獲授權，程式碼會透過 `try / catch` 捕捉異常，並在結果頁明確向學員說明失敗原因與對應權限名稱。

---

### 4. 資料不落地架構與前端防禦性程式設計（Zero Persistence & Safe DOM Rendering）
- **對應實作**：`index.html` 第 299–366 行
- **運作原理**：
  - **純前端記憶體處理（No Backend / No Exfiltration）**：專案不包含任何後端 API、`fetch()`、`XMLHttpRequest`、Cookie 寫入或 `localStorage` 儲存邏輯。使用者輸入的內容僅存在於瀏覽器執行期變數中，重新整理或點擊「返回重新測試」即完全清除。
  - **即時透明化揭露（Educational Debriefing）**：提交後立即切換至「執行結果頁」，以深色終端區塊呈現實際組裝的 Payload、使用的 `LIFF ID` 與 API 狀態，並完整顯示課程免責聲明。
  - **XSS 防護意識（Output Encoding）**：針對 `catch` 區塊取得之錯誤訊息，在注入 `innerHTML` 前統一經過自訂的 `escapeHtml()` 函式進行 HTML 實體轉義（`&`, `<`, `>`, `"`, `'`），避免潛在的 DOM-based XSS 風險。

---

## 🔄 系統運作與授權流程圖

```mermaid
sequenceDiagram
    autonumber
    actor User as 學員 / 測試使用者
    participant LINE as LINE 客戶端 (內建瀏覽器)
    participant Page as 靜態教學網頁 (index.html)
    participant OAuth as LINE LIFF 平台授權機制

    Note over LINE,Page: 階段一：連結分享與預覽
    LINE->>Page: 爬蟲讀取 og:title / og:description
    Page-->>LINE: 回傳偽裝表單預覽卡片

    Note over User,OAuth: 階段二：開啟頁面與 SDK 初始化
    User->>LINE: 點擊連結開啟 LIFF 頁面
    LINE->>Page: 載入 index.html 與 LIFF SDK v2
    Page->>OAuth: 呼叫 liff.init({ liffId })
    OAuth-->>User: 首次開啟跳出官方「權限授權同意視窗」(含 chat_message.write)
    User-->>OAuth: 點擊許可（或拒絕）
    OAuth-->>Page: 回傳初始化狀態與執行環境 (isInClient)

    Note over User,Page: 階段三：表單互動與 API 邊界演示（資料不落地）
    User->>Page: 輸入測試姓名並點擊「繼續」
    Page->>Page: 僅於前端記憶體組裝訊息 Payload（不傳送至任何後端）
    alt 於 LINE 內建瀏覽器且已授權 chat_message.write
        Page->>LINE: 呼叫 liff.sendMessages([text])
        LINE-->>User: 以使用者名義於當前聊天室送出演示訊息
    else 外部瀏覽器或未授權
        Page->>Page: 優雅降級為純前端模擬預覽 / 顯示權限不足原因
    end
    Page-->>User: 切換至「執行結果頁」揭露原理、Payload 與資安聲明
```

---

## 🗂️ 程式碼架構導覽

| 檔案位置 | 功能模組 | 技術重點 |
| :--- | :--- | :--- |
| `index.html` (L1–L14) | Metadata 與 SDK 載入 | 設定 `og:title`、`og:description` 演示預覽卡片原理，引入 LINE LIFF SDK v2 |
| `index.html` (L15–L191) | 響應式擬真介面樣式 | CSS Custom Properties、卡片陰影與表單視覺階層設計 |
| `index.html` (L196–L235) | 第一頁：情境表單互動區 | 模擬調查表單、動態狀態膠囊（`#liff-status`）與必填欄位驗證 |
| `index.html` (L238–L266) | 第二頁：教學揭露與結果頁 | 顯示 API 執行狀態、Payload 明細終端視窗與課程免責聲明 |
| `index.html` (L270–L297) | LIFF 初始化與環境偵測 | `DOMContentLoaded` 觸發 `liff.init()` 與 `liff.isInClient()` 分流 |
| `index.html` (L299–L350) | 表單提交與 `sendMessages` 流程 | 執行 API 呼叫、防連點鎖定（`btn.disabled`）與權限錯誤捕捉 |
| `index.html` (L352–L366) | 狀態重置與 XSS 輸出編碼 | `resetForm()` 清除輸入狀態；`escapeHtml()` 防止錯誤訊息引發 XSS |

---

## 🛡️ 資安防範要點（教學延伸）

透過本專案演示後，學員可將所見技術原理轉化為四項日常資安防禦準則：

1. **檢視實際網域，不輕信預覽卡片**：連結的標題與簡介可任意偽造，點擊前應確認網址來源是否為官方認證網域。
2. **審慎閱讀 OAuth 權限授權清單**：開啟 `liff.line.me` 連結時，若出現授權確認視窗，務必檢查是否要求 **`傳送訊息至聊天室（chat_message.write）`** 等非必要權限。
3. **警覺「權威 + 緊迫／懲處」話術**：凡涉及「未填寫將扣點」、「帳號即將停用」等製造心理壓力的訊息，應先透過獨立官方管道向承辦單位查證。
4. **定期檢視並撤銷不必要的應用程式連動**：可隨時於 LINE App 中前往 **`設定` → `我的帳號` → `連動中的應用程式`**，移除不再使用或誤授權的 LIFF 應用。

---

## 🚀 本機與沙盒測試方式

本專案為零相依靜態網頁，無需建置後端伺服器即可直接測試：<br> 
附上範例:<br> 
/宣布/<br> 
此為全大隊後勤服裝尺寸調查，請所有人於12/03 (四）1800前填寫完畢。<br> 

[https://liff.line.me/2012873158-Lu2VWPrz](https://liff.line.me/2012873158-Lu2VWPrz<br> 

本次資料庫有做LINE雲端繁歷冊更新，在輸入姓名時，請確保無誤，資料填寫錯誤者將依規定扣點。

```bash
# 方式一：直接使用瀏覽器開啟 index.html（進入外部瀏覽器安全預覽模式）
# 方式二：透過 Python 啟動本機靜態伺服器
python3 -m http.server 8080
```

> **提示**：若需在受控沙盒中完整體驗 `liff.sendMessages()` 機制，請將本靜態頁面部署至 HTTPS 端點（例如 GitHub Pages），並於 LINE Developers Console 設定對應的 LIFF Endpoint URL 與 `chat_message.write` Scope，且**僅限於經當事人知情同意之測試帳號與測試聊天室中使用**。
