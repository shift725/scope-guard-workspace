# ScopeGuard MVP 實作計畫

依據為 [原始工單](<../ScopeGuard — MVP 開發工單.md>)。使用者已選定 4 小時方案。資料欄位、API 與已確認的產品規則見 [設計與驗收對照](../SPEC.md)。本機 Git 已初始化；以下是開發預算與預期結果，產品驗證為 **NOT RUN**。

## 工時與里程碑

開發預算自核可開始實作起算。先打通一位使用者從建立基準到查看已接受追加費用的流程。權限、負面案例與測試隨各功能加入，預留專段做跨入口檢查。

| 累計分鐘 | 工作 | 階段驗收 |
|---|---|---|
| 0–20 | 產品目錄權限與 Git 分工確認後，建置 Python venv、Django 5.2 LTS、DRF、drf-spectacular、SQLite 與 migration | 本機可啟動，空 DB 可 migrate；確認實際套件相容性、鎖定安裝版本，記錄乾淨基準。[Django 支援版本](https://www.djangoproject.com/download/#supported-versions) |
| 20–40 | 建立專案、一次寫入整份基準，提供擁有者的查詢入口 | 201 含基準 id；空基準、非法費率與無效子項被拒；失敗後父子筆數不變。基準僅可讀。 |
| 40–65 | 建立／讀取變更，完成分類（BR-01）、計價（BR-02）與快照（BR-03） | 三種分類表逐列測，含缺關聯、多餘關聯、跨專案、負數、零額外工時、未知類型；驗證整元邊界及新舊費率。 |
| 65–85 | 決策轉換（BR-04）及專案統計（BR-05） | 兩種合法終態各成功一次；重送及逆向決策回 409 且決策時間固定；空摘要為零，混合資料只計已接受額外項。 |
| 85–125 | 完成跨帳號、欄位白名單、Session／CSRF、輸入與並行驗證 | 跑業務與 API 測試並比對資料庫；記錄兩獨立連線競爭結果；瀏覽器顯示檢查併入端對端驗收。 |
| 125–145 | 可重跑的 seed、OpenAPI 與可操作的 Swagger | 連跑 seed 兩次，專案、帳號、基準與變更筆數固定，既有決策保留。schema 可驗證，九個操作齊備，一般帳號可在 Swagger 真的送出寫入。 |
| 145–165 | 完成 README、四份交付文件及乾淨環境的全流程紀錄 | 依下列驗收劇本核對實際資料、狀態與統計。把實作期間已記錄的測試、提示詞與取捨整理進文件。 |
| 165–210（4 小時版） | 輕量 Vue 3 展示，Vite、Composition API、JavaScript、Fetch | 專案列表、建立入口、詳情與評估表單可合併在兩個畫面。顯示後端報價、終態、摘要與 loading／empty／error。實際操作並執行前端 build。 |
| 210–240（4 小時版） | 緩衝、缺陷修正、重新驗收 | 乾淨啟動、全套測試、展示及文件與實際行為一致；回報實測結果及已知限制。 |

**時間取捨。** 3 小時版在第 165 分鐘起保留最後 15 分鐘做回歸與展示，以 Swagger 作為完整操作介面。4 小時版僅在後端、資安、seed、Swagger 與必要文件均已驗過，且尚餘至少 75 分鐘時開始 Vue。否則把剩餘時間還給未達標的驗收並交付 Swagger。優先省去樣式打磨、獨立第三頁與非必要表單；§17 列出的文件、migration、自動化測試、真實操作紀錄都保留。若時間到仍有必驗項失敗或未跑，記錄缺口與狀態。

## 實作順序與驗證入口

執行順序與 checkpoint 見 [待辦清單](todo.md)。套件先在本機 venv 解析、跑 `python -m pip check` 後固定於產品 repo。後端指令於產品的 `backend/`、使用已啟用的專案 venv 執行；首次建環境可在產品根目錄用 `python -m venv .venv`。以下為預定指令。

| 時機 | 驗證 |
|---|---|
| 空環境 | `python -m pip install -r requirements.txt`、`python -m pip check`、`python manage.py check`、`python manage.py migrate`、`python manage.py makemigrations --check --dry-run` |
| 開發過程 | `python manage.py test scopeguard.tests.test_projects`、`python manage.py test scopeguard.tests.test_evaluation`、`python manage.py test scopeguard.tests.test_decisions`、`python manage.py test scopeguard.tests.test_security` |
| 整合 | `python manage.py test`、`python manage.py spectacular --validate --file schema.yml`（輸出到工作用暫存位置或忽略檔）、`python manage.py seed_demo` 連跑兩次，對照前後筆數 |
| 真實操作 | `python manage.py runserver`，以瀏覽器的一般帳號從登入到決策、summary，留下步驟、預期、實際、是否通過。若有 Vue，從 `frontend/` 執行 `npm.cmd ci`、`npm.cmd run build`、`npm.cmd run dev` |

以 Django TestCase／DRF APITestCase 對照 API 與持久化結果。另以 TransactionTestCase、各自的連線及測試用檔案型 SQLite，同時送出不同決策，驗證只有一筆成功、另一筆回衝突且資料一致；依序重送另測。工具或資料庫鎖定造成的失敗記錄原始現象。「相容 MySQL」在本次代表避免專用 SQL、trigger 與鎖定語意；實測資料庫為 SQLite，MySQL 執行狀態單列。

## 展示與端對端驗收劇本

1. **乾淨啟動。** 使用全新本機環境及獨立空資料庫依 README 安裝、migrate、seed。seed 僅使用保留的虛構帳號與測試專案，首建時從本機取得展示密碼。再次執行不增列、不覆寫決策、不重設密碼。若遇同名使用者資料且無法辨識來源，停止並說明，保留原資料。
2. **核對 seed。** 兩位一般使用者，指定電商專案時薪 NT$1,500，三個基準為 Email 與密碼登入、商品列表與搜尋、訂單列表。三筆展示變更初始 PENDING，提示文字 NT$0、Google OAuth 240 分鐘 NT$6,000、Excel 匯出 180 分鐘 NT$4,500。初始摘要為零。
3. **走完整鏈。** 用 A 登入，在 Swagger 建立另一個有基準的專案、時薪 NT$1,500。新增三筆對應上述情境，先驗全為 PENDING、摘要為 0。接受 Excel、拒絕 OAuth、接受釐清，預期最後僅累計 **NT$4,500、180 分鐘**。重送 Excel 決策應回 409，摘要與決策時間固定。
4. **更換身分。** 用 B 開另一個瀏覽器工作階段，清單看不到 A 的專案；讀取 A 的明細、嘗試新增變更或決策均回 404，回 A 查看資料仍完整。以含標記及引號的虛構描述確認實際交付介面只顯示文字。
5. **保存證據。** 每一步記操作、預期、實際、執行方式與結果；測試資料與輸出遮除憑證。README 記資料模型、計價、權限及條件更新的理由與替代方案。最終摘要附重要檔案、失敗或未跑項目、規格偏差與待人工確認事項。

## 文件驗收與審查

| 產品交付 | 驗收內容 |
|---|---|
| README、.env.example、.gitignore | 面試官僅憑產品 repo 就能從乾淨環境啟動、登入、跑測試及 Demo；設定範例與忽略規則經檢查；列出技術取捨、已知限制與前端交付形式。 |
| docs/SECURITY.md、docs/ACCEPTANCE.md | SEC-01～04 各列風險、防護、驗證與實際結果；§12 每一項可回溯到測試或步驟，另附上述端對端實際紀錄。 |
| docs/AI_LOG.md | 記工具、2～3 個實際 prompt、方案、影響檔案、風險、驗證與真實決策。人工採納與節省工時由開發者補充，有估算再註明依據。 |
| docs/PRODUCT_PROPOSAL.md | 1～2 頁涵蓋使用族群、問題、至少兩種替代方案、差異化、價值與範圍、首客取得、收費假設、成本風險、首月三里程碑、7～14 天驗證、門檻及失敗後方向。競品事實附可靠來源，假設與未來驗證清楚註明。 |

金額、條件更新及帳號隔離已由另一個唯讀對話依工單檢視設計風險；本輪完成的是規格審查，所有執行證據須來自後續產品。規劃檔保留在工作區，產品 repo 的 README 及交付文件須可獨立閱讀。
