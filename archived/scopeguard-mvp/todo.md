# ScopeGuard MVP 待辦

> 位置：T14 交付版回歸及本機驗收已通過。規格、計畫與證據已歸檔，開發者的人工確認事項見里程碑 F。

工時計入實際工作時段，等待額度重設期間暫停。里程碑 A–E 累計約 11、17、26、40、52 分鐘。T12 約 6 分鐘，T13 約 10 分鐘（台北時間 2026-12-13 02:20–02:30）。Vue 合計約 16 分鐘，低於 45 分鐘上限。T14 回歸與歸檔約 6 分鐘。專案累計約 74 分鐘，低於 240 分鐘預算。

2026-12-12 基準檢查：兩個 repo 的 `git log -1` 分別回報規劃 `bbd6d41`、產品 `a288c02`。規劃前兩處 `git status --short --branch` 皆只顯示 `## main...origin/main`。產品 `git ls-tree -r --name-only HEAD` 只有 `.gitignore`、`README.md`。初始化時已檢查兩處 origin，產品忽略規則已檢查 5 個應忽略路徑及 2 個可追蹤路徑。

各項實際結果記於對應任務，尚未執行的產品驗證為 **NOT RUN**。各里程碑更新「位置」。相對路徑以產品根目錄為準，`app/` 代指 `backend/scopeguard/`。尺寸 S 為 1–2 檔，M 為 3–5 檔，僅計版本控制內的檔案。

指令使用 PowerShell。T1 在產品根目錄執行。自 T2 起，Django 指令在產品 `backend/` 以 `$py = (Resolve-Path ..\.venv\Scripts\python.exe).Path` 取得直譯器，使用 `& $py manage.py …`。所有命令的設定與展示憑證由環境提供，驗收紀錄只留非敏感輸出。工時與瀏覽器步驟見 [實作計畫](plan.md)。

## 環境與資料庫（0–20 分鐘）

- [x] **T1 建立可重現的 Python 環境**（起點，S）
  - 檔案包含 `backend/requirements.txt`、`.env.example`。
  - 在產品根目錄執行 `python -m venv .venv`，解析 Django 5.2、DRF、drf-spectacular 並固定版本。以 `.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt` 安裝，再跑 `.\.venv\Scripts\python.exe -m pip check`。
  - 相依檢查成功，`.env.example` 僅列設定名稱與用途，既有忽略規則涵蓋 venv 與本機憑證。
  - **PASS**。2026-12-12 在產品根目錄建立 venv，鎖定 15 個套件後以 `pip install --force-reinstall -r backend/requirements.txt` 全數重裝，`pip check` 回傳 `No broken requirements found.`。實際匯入版本為 Python 3.12.10、Django 5.2.20、DRF 3.18.3、drf-spectacular 0.30.0。
  - `git check-ignore` 確認 3 個本機路徑被忽略、2 個交付檔可追蹤。範例檔的 5 個設定值皆為空，`git status --short --untracked-files=all` 僅列出 `.env.example` 與 `backend/requirements.txt`。

- [x] **T2 啟動 Django**（依 T1，M）
  - 檔案包含 `backend/manage.py`、`backend/config/__init__.py`、`backend/config/settings.py`、`backend/config/urls.py`、`app/__init__.py`。
  - 執行 `& $py manage.py check` 及 `& $py manage.py runserver --noreload`，確認啟動後結束該伺服器。
  - 業務 app 與 DRF 載入成功，系統檢查通過。設定涵蓋 Session、CSRF、SQLite 及可指定的專用測試資料庫。
  - **PASS**。開工前重跑 `pip check` 通過。新增五個啟動檔後，`manage.py check` 回報 `System check identified no issues (0 silenced).`。實際載入業務 app、DRF 與 schema app，核對 Session 驗證、預設登入權限及獨立的 SQLite 測試路徑。
  - `manage.py runserver 127.0.0.1:0 --noreload` 實跑，`GET /api-auth/login/` 回 HTTP 200，表單含使用者欄位與 CSRF 欄位。另以啟用 CSRF 檢查的 client 送出缺 token 的登入 POST，回 403。結束驗收後，埠 58839 的監聽數為 0。啟動時提示 15 筆 Django 內建 migration 待套用，列入 T3。

- [x] **T3 套用初始資料模型**（依 T2，M）
  - 檔案包含 `app/models.py`、`app/migrations/__init__.py`、`app/migrations/0001_initial.py`、`app/tests/__init__.py`、`app/tests/test_models.py`。
  - 在專用空資料庫跑 `& $py manage.py migrate`、`& $py manage.py showmigrations scopeguard`、`& $py manage.py makemigrations --check --dry-run`，再跑 `& $py manage.py test scopeguard.tests.test_models`。
  - 初始 migration 已套用，後續無待產生的變更。模型測試直接寫入資料庫，驗證外鍵、費率、分鐘、金額及終態與決策時間的約束。
  - **PASS**。先寫測試，首次執行因 `scopeguard.models` 尚不存在而失敗。建立模型及初始 migration 後，在全新、受 Git 忽略的 `backend/db.sqlite3` 套用 16 筆 migration。輸出含 `scopeguard.0001_initial... OK`、`[X] 0001_initial`、`No changes detected`。
  - 指定模型測試與預設 `manage.py test --noinput` 都發現並通過 10 個測試。涵蓋 4 條外鍵、受引用基準的刪除保護、數值邊界、列舉與終態時間配對。重讀本機資料庫，三張業務表均為空，`PRAGMA integrity_check` 回 `ok`，`foreign_key_check` 回 0 列。測試資料庫已清除。

- [x] **里程碑 A**　Python 3.12.10、Django 5.2.20、DRF 3.18.3、drf-spectacular 0.30.0、SQLite 3.49.1。複驗啟動檢查、登入頁 HTTP 200 與監聽埠關閉。T3 新增 5 個產品原始檔，獨立唯讀複核模型、migration 與測試後無待修項。MySQL 為 NOT RUN。

## 專案與報價（20–65 分鐘）

- [x] **T4 建立並讀回原始基準**（依 T3，M）
  - 檔案包含 `app/serializers.py`、`app/services.py`、`app/views.py`、`backend/config/urls.py`、`app/tests/test_projects.py`。
  - 執行 `& $py manage.py test scopeguard.tests.test_projects`。
  - 建立專案得 201，能從清單、詳情及基準端點讀回本人資料與基準 id。基準唯讀。空清單、空白標題、非法費率或一筆無效子項回 400，父子筆數不變。另以寫入中途失敗驗證整筆回滾。
  - **PASS**。加入實作前建立請求回 404。實作後 8 個專案測試通過，全套 `manage.py test --noinput` 為 18/18，migration 檢查回 `No changes detected`。測試涵蓋外人清單與詳情隔離、欄位驗證、唯讀方法，以及子項資料庫約束失敗後父子表均無殘留。
  - 隔離資料庫的本機 HTTP 實跑：一般帳號登入後以 Session 與 CSRF 建立專案得 201，回傳基準 id 1、2；專案清單、詳情及基準清單均得 200，讀回內容與建立結果相符。獨立唯讀審查確認權限與交易範圍，無待修項。

- [x] **T5 登記變更並保存報價**（依 T4，M）
  - 檔案包含 `app/services.py`、`app/serializers.py`、`app/views.py`、`backend/config/urls.py`、`app/tests/test_evaluation.py`。
  - 執行 `& $py manage.py test scopeguard.tests.test_evaluation`，逐列核對三種類型的關聯、分鐘、分類與金額。
  - 釐清為 0 分鐘、0 元。未知類型、缺少或多餘的關聯、跨專案關聯、非法分鐘一律回 400。費率 1～1,000,000、分鐘上限 60,000 均測上下界及界外值。時薪 NT$1,500、180 分鐘得 NT$4,500。同為 1 分鐘，時薪 NT$29 得 NT$0，時薪 NT$30 得 NT$1。清單與明細能讀回 PENDING 評估。調整費率後舊快照與費用固定，新紀錄採新費率。

  - **PASS**。實作前新增評估回 404，實作後 7 個評估測試通過。時薪 NT$29、NT$30 各做 1 分鐘分別保存 0 元、1 元。調整專案費率後逐筆重讀，歷史快照與費用均保留。不同專案、他人專案及不存在的基準回相同欄位錯誤。

- [x] **里程碑 B**　本機 HTTP 實跑：一般帳號建立 180 分鐘的新增功能回 201，資料庫保存時薪 NT$1,500、費用 NT$4,500、狀態 PENDING。新增功能夾帶基準 id 回 400，前後均為 1 筆。清單與明細均回 200，內容與建立結果相符。全套測試 25/25，migration 檢查回 `No changes detected`。金額與帳號隔離經獨立唯讀複核，無待修項。

## 決策與帳號隔離（65–125 分鐘）

- [x] **T6 記錄決策並取得專案摘要**（依 T5，M）
  - 檔案包含 `app/services.py`、`app/views.py`、`app/serializers.py`、`backend/config/urls.py`、`app/tests/test_decisions.py`。
  - 執行 `& $py manage.py test scopeguard.tests.test_decisions`。並行案例在檔案型 SQLite 上同步兩條獨立連線，兩方均已讀到 PENDING 才放行相反的決策。
  - 兩種合法決策各得 200。目標為 PENDING 或未知值回 400。對終態重送合法目標回 409，終態與決策時間固定。並行時一方 200、一方 409，重讀的狀態與時間等於成功回應。
  - 摘要只計本案已接受的追加項。混入待決、拒絕、已接受釐清及其他專案的資料驗證篩選，空摘要兩欄為 0。接受時薪 NT$29 的 1 分鐘追加項得 0 元／1 分鐘。另一專案接受時薪 NT$30 的兩筆 1 分鐘追加項得 2 元／2 分鐘。
  - **PASS**。新路徑實作前回 404。實作後定向測試 6/6，全套 `manage.py test --noinput` 31/31，`makemigrations --check --dry-run` 回 `No changes detected`。兩條獨立 SQLite 連線在同時讀到 PENDING 後送出相反決策，一方回 200、一方回 409，重讀的終態與時間符合成功回應。獨立唯讀複核驗證條件式更新與摘要篩選，無待修項。
  - 一般帳號本機 HTTP 實跑，接受 180 分鐘追加、拒絕 240 分鐘追加、接受零工時釐清均回 200。摘要從 0 元／0 分鐘變為 NT$4,500／180 分鐘。嘗試反轉已接受的變更回 409，原決策時間與摘要維持原值。依獨立複核補上費率變更後摘要仍採已存報價的斷言，全套複驗仍為 31/31。

- [x] **T7 驗證 API 權限與錯誤契約**（依 T4–T6，M）
  - 檔案包含 `app/exceptions.py`、`app/parsers.py`、`backend/config/settings.py`、`app/tests/test_security.py`。
  - 執行 `& $py manage.py test scopeguard.tests.test_security`，針對九個操作核對 HTTP 回應與資料庫。
  - 未登入均回 403。兩個一般帳號的專案清單隔離，建立者取自 Session。B 存取 A 的專案、子集合、摘要、變更明細或決策時，與不存在的路徑資源回相同 404。B 在自己的專案引用 A 的基準或不存在的基準，兩者回相同欄位錯誤 400，資料無新增。另驗同 owner 跨專案的基準也回 400。
  - 禁止或未知欄位回 400，禁用方法回 405，錯誤含 code、message、fields。被拒寫入後資料不變。啟用 CSRF 檢查，驗證登入與已登入寫入有／無有效 token 的結果。含標記與引號的虛構文字可完整往返。
  - **PASS**。實作前測試偵測到錯誤回應缺少統一欄位。實作後 `manage.py test scopeguard.tests.test_security --noinput` 為 8/8，包含九個未登入 403、七個跨帳號資源操作與不存在資源回相同 404，以及欄位層級 400、方法 405、重複決策 409。被拒的請求未改變資料庫。
  - 兩個獨立的本機 HTTP 工作階段實跑。B 讀取 A 的專案得 404，對 A 的變更與不存在的變更送出決策，兩者回相同的 404。A 登入時缺少 CSRF token 回 403，登入後缺少或沿用舊 token 的決策回 403，有效 token 的決策回 200，摘要為 NT$4,500／180 分鐘。獨立唯讀複核已核對 owner 查詢、錯誤結構與測試涵蓋範圍。
  - 獨立複核發現無法編碼的 Unicode 欄名可能導致錯誤回應編碼失敗。新增解析入口的回歸測試先重現問題，再驗證無效欄名與值均回統一格式的 400。一般中文、標記與引號仍能完整往返。

- [x] **里程碑 C**　`manage.py test --noinput` 39/39，包含雙連線決策 200／409。SEC-01 驗證 Session 與物件所有權。SEC-02 驗證欄位拒絕與資料庫結果。SEC-03 通過虛構文字的 JSON 和資料庫往返，實際介面顯示仍為 NOT RUN，列入 T10。SEC-04 驗證登入與三個寫入操作的 CSRF，確認本機設定受到忽略，`.env.example` 的 5 個設定皆為空。Migration 檢查回 `No changes detected`。

## 示範資料與 Swagger（125–145 分鐘）

- [x] **T8 建立可重跑的示範資料**（依 T4–T6，可與 T7 分開，M）
  - 檔案包含 `app/management/__init__.py`、`app/management/commands/__init__.py`、`app/management/commands/seed_demo.py`、`app/tests/test_seed.py`。
  - 在專用空庫連跑兩次 `& $py manage.py seed_demo`，再跑 `& $py manage.py test scopeguard.tests.test_seed`。
  - 固定兩個一般帳號、一個指定電商專案、三個基準及三筆變更。費用依序為 NT$0、NT$6,000、NT$4,500。已決策紀錄與既有密碼在重跑後維持原值，遇到無法辨識來源的同名資料則中止並保留原資料。
  - **PASS**。全新隔離 SQLite 實際連跑兩次 `manage.py seed_demo`，帳號／專案／基準／變更筆數皆為 2／1／3／3。第二次執行省略示範密碼環境變數。三筆初始報價為 NT$0、NT$6,000、NT$4,500，費率快照均為 NT$1,500，狀態均為 PENDING。驗收資料庫已清除。
  - 定向 7/7，全套 `manage.py test --noinput` 46/46，migration 檢查回 `No changes detected`。重跑保留已完成決策、兩個帳號的密碼及他人同名專案。初次建立中途失敗會整筆回滾。獨立複核後補驗部分還原情境，缺少示範變更時命令回報不完整並保留原資料。
  - 示範帳號為 `scopeguard-demo-a` 與 `scopeguard-demo-b`。首次執行從環境取得 `SCOPEGUARD_DEMO_PASSWORD_A` 與 `SCOPEGUARD_DEMO_PASSWORD_B`。既有資料以保留帳號與示範資料識別，重跑僅核對完整性。

- [x] **T9 以一般帳號操作 Swagger**（依 T7、T8，M）
  - 檔案包含 `backend/config/urls.py`、`backend/config/settings.py`、`app/views.py`、`app/serializers.py`。
  - 執行 `& $py manage.py spectacular --validate --file schema.yml` 及 `& $py manage.py runserver`，從 `/api-auth/login/` 登入後在 `/api/docs/` 實際操作。
  - Schema 驗證通過，逐一核對九個 HTTP 操作的輸入、輸出與錯誤。一般帳號建立專案、提交評估、記錄決策依序得 201、201、200，記錄回應中的資源 id。
  - **PASS**。`manage.py spectacular --validate --fail-on-warn --file schema.yml` 結束碼 0。九個操作逐一核對 Session cookie、整數路徑 id、成功 schema，以及 400／403／404／409 的適用範圍。三個寫入均有獨立輸入與輸出 schema 及可操作範例。依獨立複核補齊基準至少一項、拒絕未列欄位及三類工時規則，已重新驗證。輸出檔受 Git 忽略。
  - Playwright 啟動獨立 Chrome。匿名開啟 `/api/docs/` 導向 `/api-auth/login/?next=/api/docs/`。直接開登入頁亦能在登入後回 Swagger。Swagger 載入九個操作，Try it out／Execute 實際建立專案（201，id 2）、提交評估（201，id 4）、接受該評估（200），並取得摘要（200，NT$4,500／180 分鐘）。本機伺服器與獨立資料庫均已清理。
  - Swagger UI 靜態資源使用 jsDelivr 5.34.1，需要瀏覽器能連至該 CDN。已停用遠端 schema 驗證器，本機 schema 與實際 API 請求維持同源。Playwright 驗收工具安裝在受忽略的 `.venv`，供下一項完整瀏覽器驗收使用。

- [x] **里程碑 D**　seed 前後 2／1／3／3，OpenAPI 驗證零警告，Chrome 的三次寫入為 201／201／200。全套 `manage.py test --noinput` 46/46。

## 文件與展示選擇（145–165 分鐘）

- [x] **T10 依 README 完成乾淨環境驗收**（依 T7–T9，M）
  - 檔案包含 `README.md`、`docs/SECURITY.md`、`docs/ACCEPTANCE.md`。
  - 在全新 venv 及獨立空資料庫依 README 安裝，跑 `python -m pip check`、`python manage.py migrate`、`python manage.py seed_demo`、`python manage.py test`、`python manage.py runserver`，再依計畫的瀏覽器劇本操作。
  - 最終摘要 NT$4,500／180 分鐘，重送 409，另一帳號讀寫回 404。介面安全顯示測試文字。工單 §12 的 8 個正常、11 個異常及 SEC-01～04 均對應測試名稱或操作步驟，各列預期、實際及狀態。
  - **PASS**。Python 3.12.10 全新 venv 安裝 15 個鎖定套件，`pip check` 回 `No broken requirements found.`。空白 SQLite 3.49.1 遷移成功，seed 連跑兩次，`manage.py test --noinput` 46/46，OpenAPI 驗證無警告。
  - 兩個獨立的 Chrome 工作階段實跑 Swagger。A 建立專案 id 2，登記變更 id 4／5／6，最後摘要 NT$4,500／180 分鐘。重送 Excel 決策回 409，原決策時間保留。B 清單為空，四個對 A 的讀寫均回 404。A 重讀仍有原三筆。含標記與引號的文字在 JSON 與 Swagger 回應區完整顯示，未產生對應 DOM 元素。專用伺服器、資料庫及 venv 已清理。
  - 交付 README、SECURITY 與 ACCEPTANCE。機器核對 8 個正常、11 個異常、8 個瀏覽器步驟、SEC-01～04、15 個測試對照與檔案連結。獨立唯讀複核後補上各資安風險、雙帳號 id 的使用差異與技術取捨。

- [x] **T11 完成產品提案與 AI 協作紀錄**（T1 起累積，T10 後核對實績，S）
  - 檔案包含 `docs/PRODUCT_PROPOSAL.md`、`docs/AI_LOG.md`。
  - 從產品根目錄用 `Get-Content -Encoding utf8 docs/PRODUCT_PROPOSAL.md,docs/AI_LOG.md` 閱讀交付內容，逐項對照工單 §14–15。
  - 提案約 1–2 頁，含至少兩個替代方案、來源、價格假設、首月里程碑與 7～14 天驗證門檻。協作紀錄含 2～3 個實際 prompt、取捨及驗證。開發者尚未提供的估計或判斷標為待補。
  - **PASS**。逐項對照工單 §14–15。兩個競品均引用官方說明，提案含 12 天驗證、三個首月里程碑及成功和失敗判準。收費與營運成本明示為假設，市場驗證為 NOT RUN。AI 協作紀錄含三段實際指令及已重現的修正，人工審查意見與節省工時待開發者補記。相對連結、文件格式與命令再核對通過。

- [x] **里程碑 E**　核對後端、資安、seed、Swagger、必要文件及乾淨環境操作證據。複跑 `manage.py test --noinput` 46/46，OpenAPI 驗證零警告。已用約 52 分鐘，240 分鐘預算尚餘約 188 分鐘，超過 75 分鐘門檻。按已核可計畫選用 Vue，T12、T13 合計最多 45 分鐘，保留 30 分鐘回歸。

## 展示與最終回歸（最遲第 240 分鐘結束）

- [x] **T12 透過 Vue 查看本人專案**（依里程碑 E 選用 Vue，M）
  - 檔案包含 `frontend/package.json`、`frontend/package-lock.json`、`frontend/index.html`、`frontend/vite.config.js`、`frontend/src/main.js`。
  - 在產品 `frontend/` 跑 `npm.cmd ci`、`npm.cmd run build`、`npm.cmd run dev`，透過 Vite 同源代理登入。
  - 安裝與建置成功，一般帳號可在 Vue 頁面讀到後端回傳的本人專案名稱與費率。
  - **PASS**。開工前確認規劃 `32cf121` 與產品 `32bc676` 均和 `origin/main` 同步，工作樹乾淨。產品新增 5 個前端檔，鎖定 Vue 3.5.47、Vite 8.4.2 與 Vue 外掛 6.1.1。`npm.cmd ci` 安裝 36 個套件，`npm.cmd run build` 成功。相依和輸出受 Git 忽略。
  - Chrome 159.0.8154.58 透過 `npm run dev` 的同源代理實測，兩個一般帳號都由登入頁回到同一 Vite 來源，登入 POST 回 302，專案清單回 200。A 看到「某電商網站開發專案」及 NT$1,500 的時薪，B 看到空白狀態。另驗鍵盤登入、320／768／1024／1440px 無水平溢出、載入、模擬 503 與非陣列回應後重試成功。
  - 獨立複核確認保留原始 Host 與 Django 的 Session／CSRF 驗證，並補上非預期回應格式的處理。驗收伺服器與專用 SQLite 已清理。

- [x] **T13 在 Vue 完成評估與決策**（依 T12，M）
  - 檔案包含 `frontend/src/main.js`、`frontend/src/App.vue`、`frontend/src/api.js`。
  - 在 `frontend/` 跑 `npm.cmd run build`、`npm.cmd run dev`，由瀏覽器建立專案、檢視基準、登記變更及決策。
  - 頁面讀回後端報價與摘要，並可觀察 loading、empty、error 及文字顯示。T12、T13 合計達 45 分鐘仍未通過時，列出 Vue 的 FAIL／NOT RUN，改用已驗證的 Swagger 進入 T14。
  - **PASS**。Vue 建置成功。Chrome 159.0.8154.58 用 A 新建專案 id 2 與三項基準（201），建立前空白名稱回 400 並可更正。四筆變更 id 4／5／6／7 均回 201，後端報價為 NT$0、NT$6,000、NT$4,500、NT$750，涵蓋三種變更類型。含 HTML 標記與引號的描述在 Vue 顯示為純文字。
  - 接受 Excel 與釐清、拒絕 OAuth 均回 200，修改排序維持待決，摘要為 NT$4,500／180 分鐘。從舊分頁送出相反決策得 409，頁面顯示衝突並讀回已接受的狀態與原決策時間。B 清單為空，直達 A 的詳情時，專案、變更與摘要各回 404，頁面無專案資料。
  - 獨立複核後改用單一可取消的讀取流程刷新詳情及摘要。已複驗送出期間離開並返回同一專案、前導零路徑、模擬已登入的 CSRF 拒絕，以及載入、空白、錯誤狀態。320／768／1024／1440px 無水平溢出。驗收伺服器與臨時 SQLite 已清理。產品異動限當項 3 個檔案。

- [x] **T14 重跑交付版並核對完成條件**（Swagger 依 T10、T11，交付 Vue 另依 T13，M）
  - 檔案包含 `README.md`、`docs/ACCEPTANCE.md`、`docs/SECURITY.md`。
  - 在 `backend/` 跑 `& $py manage.py check`、`& $py manage.py makemigrations --check --dry-run`、`& $py manage.py test`、`& $py manage.py spectacular --validate --file schema.yml`。交付 Vue 時另在 `frontend/` 跑 `npm.cmd run build`。
  - 以交付介面重走雙帳號劇本，核對實際金額、決策及權限。依工單 §17–18 核對檔案、操作結果、技術取捨及已知限制。
  - **PASS**。Django 系統檢查 0 個問題，migration 檢查回 `No changes detected`，全套測試 46/46，OpenAPI 驗證零警告。Node.js 26.13.1 用 `npm.cmd ci` 安裝 36 個套件，Vite 8.4.2 建置完成。Chrome 159.0.8154.58 由 Vite 預覽載入 `dist` 的編譯資產。
  - A 建立專案和三項基準（201），再登記四筆變更（4 × 201），回傳 NT$0／6,000／4,500／750。接受 Excel、拒絕 OAuth、接受釐清（3 × 200），保留修改項待決。摘要為 NT$4,500／180 分鐘。舊頁重送回 409，顯示既有終態及原決策時間。
  - B 的清單為空。直接開啟 A 的詳情、變更清單與摘要皆回 404，並從同源 Swagger 實際讀取 A 的變更、建立變更與送出決策，三個操作均回 404。A 重讀保留四筆變更、原決策時間及摘要。另驗證純文字顯示、320 至 1440 px 的四個寬度與模擬決策 CSRF 403，驗收伺服器與資料庫已清理。
  - 更新產品 README、ACCEPTANCE 與 SECURITY，機器核對工單的 13 組交付、24 個本機連結、8 筆 Swagger 與 6 筆 Vue 步驟、8 個正常與 11 個異常案例、16 個測試對照及 SEC-01～04。Git 忽略規則覆蓋本機環境、建置輸出與暫存 schema。掃描產品新增行及新檔，規劃用語僅命中產品文件正常使用的「驗收」等字樣。

- [x] **里程碑 F**　已對照工單 §17–18。獨立唯讀複核核對交付、計價及帳號隔離的實跑證據，指出模擬 CSRF 的敘述須限定在決策流程，及口試說明須列為人工確認。已修正交付紀錄及補列下方事項。本機產品驗收未發現規格偏差或 FAIL。
  - **NOT RUN**：MySQL、Chrome 以外瀏覽器、正式部署及市場驗證。
  - **待開發者本人確認**：能否用實際流程說明資料模型、API、業務規則、資安設計與技術取捨。人工程式審查意見與 AI 協作實際節省的工時也待本人補記。
