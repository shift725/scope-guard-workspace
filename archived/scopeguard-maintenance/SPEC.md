# ScopeGuard 基準維護、評估維護與登出

2026-12-13 已確認能力地圖、模組順序及歷史紀錄處理規則，並追加既有專案的原始基準新增功能。

## 目標

讓接案者用一般帳號在 Vue 專案詳情新增原始基準、修正或刪除符合條件的基準與評估，並從頁首登出。面試官能直接在 Vue 操作及驗證這些功能。

這是 MVP 驗收後的擴充。開放未被引用的基準與待決評估維護，保留已引用的基準、已決策的紀錄及歷史費率快照。符合刪除條件的資料由擁有者確認後永久刪除。[MVP 工單](<../../ScopeGuard — MVP 開發工單.md>) · [MVP 設計與驗收對照](../scopeguard-mvp/SPEC.md)

## 能力地圖

| 模組 | Vue 入口與操作 | 規格 |
|---|---|---|
| `baseline-maintenance` | 專案詳情的原始基準區提供新增、編輯與刪除入口。 | [基準維護](SPEC-baseline-maintenance.md) |
| `assessment-maintenance` | 專案詳情的待決評估卡片提供編輯與刪除入口。 | [評估維護](SPEC-assessment-maintenance.md) |
| `session-logout` | 已登入的 Vue 頁首提供登出按鈕。 | [登出](SPEC-session-logout.md) |

基準新增、編輯與刪除、評估維護及登出均已實作並通過整合驗收。評估可引用新增後的基準，沿用同專案關聯及引用保護規則。

## 共通驗收方向

- 以一般帳號從 Vue 登入，操作自己的專案並在重新整理後核對結果。跨帳號的直接寫入請求須由後端拒絕，畫面按鈕與 API 規則一致。
- 刪除須先顯示項目名稱及確認選項。取消時維持原畫面，後端拒絕時顯示原因並讓清單反映最新狀態。成功後更新相關清單與可用操作。
- 建立、維護、決策與登出沿用 Django Session 與 CSRF。OpenAPI 文件隨對外端點同步更新。整段展示流程可在 Vue 操作。
- 自行完成現有架構內的欄位驗證、提示、測試與文件。擴充至已引用基準、已決策評估、資料庫結構變更或新增主要依賴前先確認。禁止用真實資料進行刪除驗收或將測試密碼寫入文件。

## 共用驗收指令

後端指令在產品 `backend/` 執行。用獨立 SQLite 和終端機環境變數完成測試與瀏覽器驗收。

```powershell
$env:DJANGO_SECRET_KEY = [guid]::NewGuid().ToString()
$env:SCOPEGUARD_TEST_DB_DIR = [IO.Path]::GetTempPath()
$env:SCOPEGUARD_DB_PATH = Join-Path $env:SCOPEGUARD_TEST_DB_DIR "scopeguard-review-$([guid]::NewGuid()).sqlite3"
$schemaPath = Join-Path $env:SCOPEGUARD_TEST_DB_DIR "scopeguard-schema-$([guid]::NewGuid()).yml"
& ..\.venv\Scripts\python.exe -B manage.py test --noinput
& ..\.venv\Scripts\python.exe -B manage.py makemigrations --check --dry-run
& ..\.venv\Scripts\python.exe -B manage.py spectacular --validate --fail-on-warn --file $schemaPath
```

前端指令在產品 `frontend/` 執行。

```powershell
npm.cmd run build
npm.cmd run preview
```

瀏覽器驗收使用建置預覽。先在上述專用資料庫執行 `& ..\.venv\Scripts\python.exe -B manage.py migrate --noinput`，依產品 README 秘密輸入示範密碼，執行 `& ..\.venv\Scripts\python.exe -B manage.py seed_demo`，再以 `& ..\.venv\Scripts\python.exe -B manage.py runserver 127.0.0.1:8000 --noreload` 照既有代理設定啟動。若預設埠已佔用，改用空閒埠並把前端終端機的 `SCOPEGUARD_BACKEND_URL` 設為同一位址。

## 詳細計畫

[實作計畫](plan.md) · [任務與驗收清單](todo.md)
