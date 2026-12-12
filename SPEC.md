# ScopeGuard MVP 設計與驗收對照

需求與驗收以 [MVP 開發工單](<ScopeGuard — MVP 開發工單.md>) 全部 18 節為準。使用者已確認基準與工時規則、費率精度與上限，以及 4 小時的展示方案。時間與驗收指令見 [實作計畫](tasks/plan.md)。

## 目標與工作位置

接案者建立原始約定，登記一次變更，取得可回溯的報價，並記下是否接受。面試官應能從乾淨環境登入，重現這條流程，並驗證另一帳號無法讀寫這些紀錄。接受代表管理者的內部決定，市場需求仍是待驗證假設。

| 用途 | 目錄 | 2026-12-12 盤點 |
|---|---|---|
| 規劃與進度 | `C:\Users\shift\Documents\codex-workspace\scope-guard` | 已建立本機 Git，origin 為 shift725/scope-guard-workspace；保存原始工單、規範與計畫 |
| 程式、migration、測試、展示與面試交付文件 | `C:\Users\shift\Documents\projects\scope-guard` | 已建立本機 Git，origin 為 shift725/scope-guard；含產品 README 與忽略規則。此目錄在目前沙箱預設寫入範圍外 |

環境實測為 PowerShell 7.7.0、Git 2.55.0.windows.2、Python 3.12.10、pip 26.1.2、Python 內建 SQLite 3.49.1、Node v26.13.1、npm 11.20.0。盤點時 Python 未啟用 venv，查無 Django、DRF、drf-spectacular、pytest。Windows 的 `py -0p` 未列出直譯器，建立環境應使用已確認的 `python`。產品相依、資料庫與測試驗收排在後續階段。

## 資料模型與責任

建議沿用工單的模組化單體和 Django ORM。產品只有一條跨三張表的流程，使用一個 Django 業務 app `scopeguard`，使同一交易及其測試可一起閱讀。框架設定放 `backend/config/`，業務程式與測試放 `backend/scopeguard/`，Vue 若交付則放 `frontend/`。

| 實體 | 欄位與關係 | 完整性 |
|---|---|---|
| User | Django 內建 User；一人擁有多個 Project | 由登入 Session 取得身分 |
| Project | id、owner FK、name、description、hourly_rate、created_at、updated_at | 名稱必填，費率 > 0；與整批基準項目在同一交易建立 |
| ScopeItem | id、project FK、title、description、created_at | 標題必填；隨初始專案建立，對外只提供讀取。已被評估引用的項目用受保護的外鍵 |
| ChangeRequest | id、project FK、scope_item 可空 FK、title、description、change_type、classification_reason、estimated_minutes、scope_classification、hourly_rate_snapshot、additional_fee、status、created_at、decided_at | 評估欄位建立即固定；只有決策能更新 status 與 decided_at；終態與決策時間一起寫入 |

- **資料庫**保存 FK、必填、正費率與快照、非負分鐘與金額，以列內 CheckConstraint 約束狀態與決策時間的配對。變更類型、分類與狀態採具名列舉。時間用具時區的時間戳。跨表同專案關係在寫入服務依已授權的專案查找 ScopeItem，並由 API 與 seed 共用此路徑。
- **Serializer**列舉可寫欄位，檢查型別、字串長度、空白、整數範圍及巢狀輸入。**Service**處理建立基準的交易、關聯規則、分類、快照、計價與終態轉換。**View**解析路徑、限定 owner、呼叫服務並轉換 HTTP 回應。以具名函式和明確參數表達業務操作；三張業務表足以保留工單要求的追溯資訊。

## 業務規則與規格歧義

| 人工選擇的類型 | 與本專案基準的關係 | 額外分鐘 | 後端產生的結果 |
|---|---|---|---|
| CLARIFICATION | 必須引用一項 | 固定 0，傳正數回 400 | IN_SCOPE，費用 0 |
| MODIFICATION | 必須引用一項 | 正整數 | OUT_OF_SCOPE，以快照計費 |
| ADDITION | 必須留空 | 正整數 | OUT_OF_SCOPE，以快照計費 |

1. 工單 §3、§8 由人判斷語意，後端驗證類型與關聯。Google OAuth 與 Excel 匯出在 seed 中建議均作新增功能，分別為 240、180 分鐘；另用測試涵蓋修改既有功能。§10 表單較 §3 少列標題、判定理由，輸入採 §3 的完整欄位。
2. §8 明訂釐清零費用。已確認欄位只記「額外」工時，釐清傳 0。原始清單至少一項，避免建立後無從補入基準。
3. 費率與快照採整數新台幣／小時，報價也存整元。費率上限 1,000,000，單筆分鐘上限 60,000。服務以 Decimal 算「費率 × 分鐘 ÷ 60」，逐筆最後一次 ROUND_HALF_UP。1 分鐘 × NT$30／小時得 NT$1；若正額外工時算出不足半元，可得零元。以整數儲存及加總可避開 SQLite 的小數運算限制。[Django 的 SQLite 小數處理](https://docs.djangoproject.com/en/5.2/ref/databases/#decimal-handling)
4. §3、§7–9 要求凍結基準與保留歷史；建議所有已建立的評估都沒有通用編輯或刪除入口。調整費率僅由測試安排，驗證舊快照與報價固定、新紀錄採新費率。決策只允許 PENDING → ACCEPTED 或 REJECTED，決策理由不是必填交付項。
5. 先依 owner 找到可見變更，再用該筆主鍵、專案鍵與 PENDING 條件做一次資料庫更新，同時寫入終態與時間。影響一列才成功，零列回 409；不可見的變更在查找時回 404。SQLite 的列鎖 API 無效，條件更新可防止兩次合法請求互相覆蓋。資料庫忙碌須與業務衝突分辨。[Django 的 SQLite 鎖定說明](https://docs.djangoproject.com/en/5.2/ref/databases/#queryset-select-for-update-not-supported)
6. 摘要即時從同一已授權專案的 ACCEPTED **且** OUT_OF_SCOPE 紀錄加總已保存的費用、分鐘；空集合回兩個零。此規模不需要彙總表、背景任務或快取。

## HTTP 契約

以下九個操作均以 `/api/v1/` 為前綴，路徑中的 `{p}` 與 `{c}` 分別是專案及變更的 id。清單回傳陣列，建立後回傳持久化後的資源。

| 方法與路徑 | 可寫欄位或用途 | 成功回應 |
|---|---|---|
| GET projects/ | 本人專案 | 200，專案摘要列含 id、name、hourly_rate |
| POST projects/ | name、description、hourly_rate、scope_items 陣列（title、description） | 201，專案詳情含已建立的基準與 id |
| GET projects/{p}/ | 讀取專案 | 200，專案欄位與基準 |
| GET projects/{p}/scope-items/ | 讀取固定基準 | 200，基準項目陣列 |
| GET projects/{p}/change-requests/ | 讀取專案的變更 | 200，變更陣列含結果與狀態 |
| POST projects/{p}/change-requests/ | title、description、change_type、scope_item（id 或 null）、estimated_minutes、classification_reason | 201，完整評估、快照、費用、PENDING 與時間欄位 |
| GET change-requests/{c}/ | 讀取變更 | 200，含輸入、後端評估及決策時間 |
| POST change-requests/{c}/decision/ | 僅 status，值為 ACCEPTED 或 REJECTED | 200，已決策的變更 |
| GET projects/{p}/summary/ | 專案已接受的追加總額與工時 | 200，accepted_additional_fee、accepted_estimated_minutes，皆為整數 |

建議統一 API 錯誤為 `{"code":"validation_error","message":"請檢查輸入欄位","fields":{"estimated_minutes":["額外工時須大於零"]}}`，無欄位錯誤時 fields 為空物件。型別、未定義欄位、禁止寫入欄位、無效關聯回 400；未登入或 CSRF 驗證失敗回 403；路徑資源不存在或不屬本人回相同的 404；對已決策的可見資源重送合法決策回 409；資源不支援的方法回 405。巢狀建立中任何一項失敗均不得留下部分資料。

登入沿用有 CSRF 防護的 Django 登入表單（DRF 的 `/api-auth/login/`），示範用一般帳號。Schema 與 Swagger UI 建議位於 `/api/schema/` 與 `/api/docs/`。登入後以同源 Session 及當下 CSRF token 實際送出 POST；若做 Vue，Vite 代理 API 與登入路徑，沿用同一瀏覽器來源。OpenAPI 分列輸入／輸出、成功與錯誤 schema，逐項核對九個操作。[DRF SessionAuthentication](https://www.django-rest-framework.org/api-guide/authentication/#sessionauthentication) · [drf-spectacular 文件](https://drf-spectacular.readthedocs.io/en/latest/readme.html)

## 資安與驗收證據

| 工單依據 | 設計與預定驗證 |
|---|---|
| §11 SEC-01 物件權限 | 全域要求登入，清單、詳情、子集合、summary 與 decision 都從本人可見資料起查。兩位一般使用者跑 API 自動測試，斷言外人清單看不到、路徑回 404、寫入後原資料完整。同一 owner 擁有兩專案時，跨專案的 scope_item 也回一般欄位錯誤。 |
| §11 SEC-02 欄位竄改 | 建立時拒收 owner、project、status、金額、快照、分類及時間等非輸入欄位；在測試中比對資料庫筆數與欄值。決策只有專用入口可寫 status。 |
| §11 SEC-03 顯示及查詢 | Django ORM 參數化查詢，輸入限制型別與長度。以含 HTML 標記、引號的虛構文字做往返測試；另在實際交付的介面驗證以文字顯示，記錄瀏覽器觀察。Vue 顯示採預設文字插值。API 回傳 JSON 本身無法證明瀏覽器安全。[Django 資安說明](https://docs.djangoproject.com/en/5.2/topics/security/) · [Vue 資安說明](https://vuejs.org/guide/best-practices/security.html) |
| §11 SEC-04 Session 與機密 | 真實登入，針對登入表單及已登入寫入使用啟用 CSRF 檢查的 client 做有／無有效 token 的對照。正式 secret、帳密、token 排除於提交及驗收紀錄；.env.example 僅列設定名稱與用途。環境說明限本機開發。[Django CSRF](https://docs.djangoproject.com/en/5.2/ref/csrf/) |
| §12、§18 完成條件 | 逐項對應 §12 的 8 個正常及 11 個異常情境，保留測試名稱、指令、實際結果；另從 README 全新環境實跑登入至 summary。§18 的「至少一項資安」與 §11 的四組要求並行驗收。未測填 NOT RUN，失敗填 FAIL 並記錄偏差。 |

## 交付界線

- 採 4 小時方案，先完成可操作的 Session＋Swagger；Vue 的投入門檻與保留時間見實作計畫。
- 工作限工單 F1–F3、本機展示及列出的文件。採用明確欄位、虛構資料與實際證據；改變商業語意、寫入範圍或對外發布需另經確認。工單 §4 的功能、真實客戶資料與虛構成效均不納入。
