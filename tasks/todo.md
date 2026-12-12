# ScopeGuard MVP 待辦

> 位置：初始提交已核對，F 模式計畫待核可。核可後從 T1 建立產品 venv 與後端相依開始。

2026-12-12 基準檢查：兩個 repo 的 `git log -1` 分別回報規劃 `bbd6d41`、產品 `a288c02`。規劃前兩處 `git status --short --branch` 皆只顯示 `## main...origin/main`。產品 `git ls-tree -r --name-only HEAD` 只有 `.gitignore`、`README.md`。初始化時已檢查兩處 origin，產品忽略規則已檢查 5 個應忽略路徑及 2 個可追蹤路徑。

以下產品驗證皆為 **NOT RUN**。任務完成時勾選，並在該項記下指令、實際輸出摘要與結果。各里程碑更新「位置」。相對路徑以產品根目錄為準，`app/` 代指 `backend/scopeguard/`。尺寸 S 為 1–2 檔，M 為 3–5 檔，僅計版本控制內的檔案。

指令使用 PowerShell。T1 在產品根目錄執行。自 T2 起，Django 指令在產品 `backend/` 以 `$py = (Resolve-Path ..\.venv\Scripts\python.exe).Path` 取得直譯器，使用 `& $py manage.py …`。所有命令的設定與展示憑證由環境提供，驗收紀錄只留非敏感輸出。工時與瀏覽器步驟見 [實作計畫](plan.md)。

## 環境與資料庫（0–20 分鐘）

- [ ] **T1 建立可重現的 Python 環境**（起點，S）
  - 檔案包含 `backend/requirements.txt`、`.env.example`。
  - 在產品根目錄執行 `python -m venv .venv`，解析 Django 5.2、DRF、drf-spectacular 並固定版本。以 `.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt` 安裝，再跑 `.\.venv\Scripts\python.exe -m pip check`。
  - 相依檢查成功，`.env.example` 僅列設定名稱與用途，既有忽略規則涵蓋 venv 與本機憑證。

- [ ] **T2 啟動 Django**（依 T1，M）
  - 檔案包含 `backend/manage.py`、`backend/config/__init__.py`、`backend/config/settings.py`、`backend/config/urls.py`、`app/__init__.py`。
  - 執行 `& $py manage.py check` 及 `& $py manage.py runserver --noreload`，確認啟動後結束該伺服器。
  - 業務 app 與 DRF 載入成功，系統檢查通過。設定涵蓋 Session、CSRF、SQLite 及可指定的專用測試資料庫。

- [ ] **T3 套用初始資料模型**（依 T2，M）
  - 檔案包含 `app/models.py`、`app/migrations/__init__.py`、`app/migrations/0001_initial.py`、`app/tests/__init__.py`、`app/tests/test_models.py`。
  - 在專用空資料庫跑 `& $py manage.py migrate`、`& $py manage.py showmigrations scopeguard`、`& $py manage.py makemigrations --check --dry-run`，再跑 `& $py manage.py test scopeguard.tests.test_models`。
  - 初始 migration 已套用，後續無待產生的變更。模型測試直接寫入資料庫，驗證外鍵、費率、分鐘、金額及終態與決策時間的約束。

- [ ] **里程碑 A**　記下 Python 與實際套件版本、migration 狀態及約束測試結果。

## 專案與報價（20–65 分鐘）

- [ ] **T4 建立並讀回原始基準**（依 T3，M）
  - 檔案包含 `app/serializers.py`、`app/services.py`、`app/views.py`、`backend/config/urls.py`、`app/tests/test_projects.py`。
  - 執行 `& $py manage.py test scopeguard.tests.test_projects`。
  - 建立專案得 201，能從清單、詳情及基準端點讀回本人資料與基準 id。基準唯讀。空清單、空白標題、非法費率或一筆無效子項回 400，父子筆數不變。另以寫入中途失敗驗證整筆回滾。

- [ ] **T5 登記變更並保存報價**（依 T4，M）
  - 檔案包含 `app/services.py`、`app/serializers.py`、`app/views.py`、`backend/config/urls.py`、`app/tests/test_evaluation.py`。
  - 執行 `& $py manage.py test scopeguard.tests.test_evaluation`，逐列核對三種類型的關聯、分鐘、分類與金額。
  - 釐清為 0 分鐘、0 元。未知類型、缺少或多餘的關聯、跨專案關聯、非法分鐘一律回 400。費率 1～1,000,000、分鐘上限 60,000 均測上下界及界外值。時薪 NT$1,500、180 分鐘得 NT$4,500。同為 1 分鐘，時薪 NT$29 得 NT$0，時薪 NT$30 得 NT$1。清單與明細能讀回 PENDING 評估。調整費率後舊快照與費用固定，新紀錄採新費率。

- [ ] **里程碑 B**　從測試結果核對一筆已保存的報價與一筆被拒絕的評估，記下快照、金額與資料筆數。

## 決策與帳號隔離（65–125 分鐘）

- [ ] **T6 記錄決策並取得專案摘要**（依 T5，M）
  - 檔案包含 `app/services.py`、`app/views.py`、`app/serializers.py`、`backend/config/urls.py`、`app/tests/test_decisions.py`。
  - 執行 `& $py manage.py test scopeguard.tests.test_decisions`。並行案例在檔案型 SQLite 上同步兩條獨立連線，兩方均已讀到 PENDING 才放行相反的決策。
  - 兩種合法決策各得 200。目標為 PENDING 或未知值回 400。對終態重送合法目標回 409，終態與決策時間固定。並行時一方 200、一方 409，重讀的狀態與時間等於成功回應。
  - 摘要只計本案已接受的追加項。混入待決、拒絕、已接受釐清及其他專案的資料驗證篩選，空摘要兩欄為 0。接受時薪 NT$29 的 1 分鐘追加項得 0 元／1 分鐘。另一專案接受時薪 NT$30 的兩筆 1 分鐘追加項得 2 元／2 分鐘。

- [ ] **T7 驗證 API 權限與錯誤契約**（依 T4–T6，M）
  - 檔案包含 `app/views.py`、`app/serializers.py`、`app/exceptions.py`、`backend/config/settings.py`、`app/tests/test_security.py`。
  - 執行 `& $py manage.py test scopeguard.tests.test_security`，針對九個操作核對 HTTP 回應與資料庫。
  - 未登入均回 403。兩個一般帳號的專案清單隔離，建立者取自 Session。B 存取 A 的專案、子集合、摘要、變更明細或決策時，與不存在的路徑資源回相同 404。B 在自己的專案引用 A 的基準或不存在的基準，兩者回相同欄位錯誤 400，資料無新增。另驗同 owner 跨專案的基準也回 400。
  - 禁止或未知欄位回 400，禁用方法回 405，錯誤含 code、message、fields。被拒寫入後資料不變。啟用 CSRF 檢查，驗證登入與已登入寫入有／無有效 token 的結果。含標記與引號的虛構文字可完整往返。

- [ ] **里程碑 C**　跑 `& $py manage.py test`，記下測試數、並行決策結果及 SEC-01～04 已取得的證據。顯示安全另在 T10 以實際介面驗證。

## 示範資料與 Swagger（125–145 分鐘）

- [ ] **T8 建立可重跑的示範資料**（依 T4–T6，可與 T7 分開，M）
  - 檔案包含 `app/management/__init__.py`、`app/management/commands/__init__.py`、`app/management/commands/seed_demo.py`、`app/tests/test_seed.py`。
  - 在專用空庫連跑兩次 `& $py manage.py seed_demo`，再跑 `& $py manage.py test scopeguard.tests.test_seed`。
  - 固定兩個一般帳號、一個指定電商專案、三個基準及三筆變更。費用依序為 NT$0、NT$6,000、NT$4,500。已決策紀錄與既有密碼在重跑後維持原值，遇到無法辨識來源的同名資料則中止並保留原資料。

- [ ] **T9 以一般帳號操作 Swagger**（依 T7、T8，M）
  - 檔案包含 `backend/config/urls.py`、`backend/config/settings.py`、`app/views.py`、`app/serializers.py`。
  - 執行 `& $py manage.py spectacular --validate --file schema.yml` 及 `& $py manage.py runserver`，從 `/api-auth/login/` 登入後在 `/api/docs/` 實際操作。
  - Schema 驗證通過，逐一核對九個 HTTP 操作的輸入、輸出與錯誤。一般帳號建立專案、提交評估、記錄決策依序得 201、201、200，記錄回應中的資源 id。

- [ ] **里程碑 D**　記下 seed 重跑前後的筆數、schema 驗證輸出與瀏覽器實際 POST 的狀態碼。

## 文件與展示選擇（145–165 分鐘）

- [ ] **T10 依 README 完成乾淨環境驗收**（依 T7–T9，M）
  - 檔案包含 `README.md`、`docs/SECURITY.md`、`docs/ACCEPTANCE.md`。
  - 在全新 venv 及獨立空資料庫依 README 安裝，跑 `python -m pip check`、`python manage.py migrate`、`python manage.py seed_demo`、`python manage.py test`、`python manage.py runserver`，再依計畫的瀏覽器劇本操作。
  - 最終摘要 NT$4,500／180 分鐘，重送 409，另一帳號讀寫回 404。介面安全顯示測試文字。工單 §12 的 8 個正常、11 個異常及 SEC-01～04 均對應測試名稱或操作步驟，各列預期、實際及狀態。

- [ ] **T11 完成產品提案與 AI 協作紀錄**（T1 起累積，T10 後核對實績，S）
  - 檔案包含 `docs/PRODUCT_PROPOSAL.md`、`docs/AI_LOG.md`。
  - 從產品根目錄用 `Get-Content -Encoding utf8 docs/PRODUCT_PROPOSAL.md,docs/AI_LOG.md` 閱讀交付內容，逐項對照工單 §14–15。
  - 提案約 1–2 頁，含至少兩個替代方案、來源、價格假設、首月里程碑與 7～14 天驗證門檻。協作紀錄含 2～3 個實際 prompt、取捨及驗證。開發者尚未提供的估計或判斷標為待補。

- [ ] **里程碑 E**　核對必要後端、資安、seed、Swagger、文件與操作證據，記下已用／剩餘分鐘。全部通過且尚餘至少 75 分鐘才做 T12、T13。否則在 T12、T13 記為「N/A，採 Swagger」並結清兩個條件項，再進入 T14。

## 展示與最終回歸（最遲第 240 分鐘結束）

- [ ] **T12 透過 Vue 查看本人專案**（依里程碑 E 選用 Vue，M）
  - 檔案包含 `frontend/package.json`、`frontend/package-lock.json`、`frontend/index.html`、`frontend/vite.config.js`、`frontend/src/main.js`。
  - 在產品 `frontend/` 跑 `npm.cmd ci`、`npm.cmd run build`、`npm.cmd run dev`，透過 Vite 同源代理登入。
  - 安裝與建置成功，一般帳號可在 Vue 頁面讀到後端回傳的本人專案名稱與費率。

- [ ] **T13 在 Vue 完成評估與決策**（依 T12，M）
  - 檔案包含 `frontend/src/main.js`、`frontend/src/App.vue`、`frontend/src/api.js`。
  - 在 `frontend/` 跑 `npm.cmd run build`、`npm.cmd run dev`，由瀏覽器建立專案、檢視基準、登記變更及決策。
  - 頁面讀回後端報價與摘要，並可觀察 loading、empty、error 及文字顯示。T12、T13 合計達 45 分鐘仍未通過時，列出 Vue 的 FAIL／NOT RUN，改用已驗證的 Swagger 進入 T14。

- [ ] **T14 重跑交付版並核對完成條件**（Swagger 依 T10、T11，交付 Vue 另依 T13，M）
  - 檔案包含 `README.md`、`docs/ACCEPTANCE.md`、`docs/SECURITY.md`。
  - 在 `backend/` 跑 `& $py manage.py check`、`& $py manage.py makemigrations --check --dry-run`、`& $py manage.py test`、`& $py manage.py spectacular --validate --file schema.yml`。交付 Vue 時另在 `frontend/` 跑 `npm.cmd run build`。
  - 以交付介面重走雙帳號劇本，核對實際金額、決策及權限。依工單 §17–18 核對檔案、操作結果、技術取捨及已知限制。

- [ ] **里程碑 F**　列出實測數字、獨立審查結果或待覆核判斷、規格偏差、FAIL／NOT RUN 與人工確認事項。依專案規範收尾並草擬 commit 訊息。
