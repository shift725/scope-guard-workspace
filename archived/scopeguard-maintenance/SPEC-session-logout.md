# Vue 登出

隸屬 `session-logout`。[能力地圖](SPEC.md)

## 目標

讓一般帳號從 Vue 頁首直接登出，在同一個瀏覽器安全地回到登入提示，或改用另一個帳號繼續展示。

## 操作與 API

- 已登入時在 Vue 頁首顯示「登出」，專案清單與詳情均可操作。送出期間避免重複點擊。
- `POST /api/v1/session/logout/` 使用現行 Session Authentication 與 CSRF，成功回 204。後端用 Django 的登出函式結束目前 Session。未登入或缺少有效 CSRF 回 403；登入狀態下使用 GET 回 405。
- 成功後清除 Vue 的專案、評估、表單及暫存狀態並顯示登入入口。已發出的舊請求回應不可重新顯示原帳號資料。失敗時顯示原因；Session 已失效則回到登入畫面。

## 技術與程式結構

沿用 Django Session、DRF 驗證、Vue 頁首和 `api.js` 的同源請求。OpenAPI 列出登出操作；既有 Django 登入與可瀏覽 API 登出流程維持相容。驗收用帶真實 CSRF 驗證的 Django 測試用戶端及兩個瀏覽器工作階段。

## 界線

- 自行完成清除畫面狀態、錯誤提示與逾期 Session 處理。
- 新增帳號管理、全裝置登出或改變 Session 策略前，先確認範圍。
- 禁止只清前端狀態而保留後端登入，或繞過 CSRF 檢查。

## 驗收

- 登入後在 Vue 專案詳情點擊登出，網路回應為 204，畫面回到登入。重新整理或使用瀏覽器返回鍵後，仍無法讀到原帳號資料，原 Session 存取受保護 API 回 403。
- 使用另一個獨立 Session 的帳號維持登入。同一 Vue 網址登入帳號 B 後，展示內容來自帳號 B。
- 刪除請求的 CSRF 權杖或用失效權杖送出登出，回 403，原 Session 仍可讀取本人資料。測試確認 GET 不會結束 Session。
- 在產品 `backend/` 執行 `& ..\.venv\Scripts\python.exe -B manage.py test scopeguard.tests.test_security --noinput`。建置及瀏覽器驗收見[共用指令](SPEC.md#共用驗收指令)。

## 未決事項

目前無待確認的產品規則。
