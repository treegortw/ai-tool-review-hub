# AI 工具審查總庫 · Mobile Bento PWA

純靜態前端外殼（託管於 GitHub Pages），透過 HTTPS `POST` JSON Body 與 Google Apps Script API 同步私人 Google Sheet 審查總庫。

## 安全設計
- 本倉庫僅包含前端 UI 外殼與 PWA 圖示／Manifest，**不含任何試算表資料、個人筆記、Google Sheet / Drive 連結、Email 或 `API_TOKEN`**。
- 所有讀取與寫入皆須經後端驗證 `API_TOKEN`，存取碼僅透過 HTTPS `POST` Body 傳送（不經 URL query string），驗證後儲存在使用者裝置本機 `localStorage`，並可隨時一鍵登出清除。
