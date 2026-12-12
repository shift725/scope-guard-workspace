# ScopeGuard — MVP 開發工單

## 1. 專案背景（Project Background）

本專案為軟體工程師求職初試作品，預計投入 3～4 小時完成具備實際操作能力的 MVP（Minimum Viable Product）。

開發者具有近 5 年全端開發經驗，主要技術為 Python、Django、Vue 3，應徵職位為後端工程師。

本專案的目的不只是完成一個可運作的產品，更重要的是展現：

- 問題理解與產品思維
- 商業邏輯的抽象與實作能力
- 資料模型與 API 設計能力
- 程式碼品質與可維護性
- 資安意識與防護能力
- 測試與異常處理能力
- 使用 AI 協作開發及驗證產出品質的能力

不追求功能數量、複雜架構或商用等級的完整性，優先確保核心業務流程具備合理性、完整性及可驗證性。

## 2. 產品概念（Product Concept）

**產品名稱：ScopeGuard**

**產品定位：接案專案的需求範圍與變更管理工具。**

**核心價值：讓每一次額外需求，都能被辨識、評估、計價及追蹤，而不是默默成為免費工作。**

### 2.1 目標使用者

- 自由接案軟體工程師
- 小型軟體開發工作室
- 網頁設計與開發公司
- 缺乏正式需求變更管理流程的小型專案團隊

### 2.2 欲解決的問題

接案專案經常面臨 Scope Creep（範圍蔓延）問題。

客戶可能在專案進行期間，透過 LINE、Email 或口頭溝通提出額外需求，例如：

- 原本只有會員登入，後續要求新增 Google 登入。
- 原本只有訂單列表，後續要求新增 Excel 匯出。
- 原本約定單一語系，後續要求支援多國語言。

這些變更容易造成：

- 原始需求與新增需求的界線模糊。
- 額外工時未被計算或收費。
- 雙方對需求範圍的認知不同。
- 缺乏可追溯的需求變更紀錄。

以上屬於待市場驗證的問題假設，不應在文件中描述為已完成市場驗證的事實。

### 2.3 產品設計原則

ScopeGuard 不取代 Jira、Notion 或其他完整專案管理工具，而是專注於「原始需求範圍與後續需求變更之間的關係」。

系統提供結構化的需求變更判定與計價流程，降低人工管理成本。

MVP 不宣稱能自動理解所有自然語言需求或判斷法律上的合約責任。

## 3. MVP 功能範圍（Scope）

僅實作以下三項核心功能。

### F1：建立專案與原始需求基準

使用者可以建立專案，設定：

- 專案名稱
- 專案說明
- 追加需求的每小時費率
- 原始需求項目清單

建立原始需求基準（Scope Baseline），作為後續需求變更判定的依據。

MVP 中，原始需求基準建立後不可直接修改，以保留判定依據。

### F2：需求變更登記與費用評估

使用者可以針對專案建立 Change Request，包含：

- 需求標題
- 需求描述
- 變更類型
- 關聯的原始需求項目（若適用）
- 預估額外工時
- 判定理由

變更類型：

- CLARIFICATION：原有需求的釐清，未增加約定工作範圍。
- MODIFICATION：修改原有需求，且超出原始約定範圍。
- ADDITION：新增原始需求未包含的功能。

後端依據結構化輸入，判定是否屬於額外工作範圍，並計算建議追加費用。

使用者負責語意上的需求判斷，後端負責業務規則驗證及費用計算。

### F3：變更決策與紀錄追蹤

使用者可以檢視需求變更的評估結果，並記錄內部決策。

每筆需求變更應保留：

- 範圍判定結果
- 判定理由
- 預估額外工時
- 評估當下的費率
- 建議追加費用
- 決策狀態
- 建立及決策時間

專案頁面應能呈現累計已接受的追加費用與額外工時。

此處的接受狀態代表專案管理者的內部決策，不代表客戶已完成正式簽署或付款。

## 4. 刻意不實作的功能（Out of Scope）

為控制開發時間，以下功能不納入 MVP：

- 完整專案管理及任務看板
- 即時聊天室
- 客戶端入口及電子簽署
- 金流與發票串接
- Email 或 LINE 通知
- 合約文件上傳與解析
- LLM 自動需求語意分析
- 複雜的組織、團隊及 RBAC 權限系統
- Redis、Celery 等非必要基礎設施
- 正式雲端部署

除非上述功能對核心流程有不可替代的必要性，否則不得自行擴充。

## 5. 技術架構（Technical Architecture）

### Backend

- Python
- Django
- Django REST Framework
- Django ORM
- drf-spectacular（OpenAPI / Swagger）
- Django TestCase、DRF APITestCase，或既有專案使用的 pytest

### Frontend

- Vue 3
- Vite
- Composition API
- JavaScript
- Fetch API 或 Axios
- 輕量 CSS 樣式

### Database

MVP 預設使用 SQLite，以降低環境設定與驗收成本。

資料模型應維持與 MySQL 等關聯式資料庫的相容性，不依賴 SQLite 專屬功能。

### Authentication

優先使用 Django 內建使用者系統及 Session Authentication。

Vue 開發環境可透過 Vite Proxy 存取後端 API，並正確處理 Session Cookie 與 CSRF Token。

不自行實作密碼加密、Token 簽章或其他加密機制。

### Architecture

採用前後端分離的 Modular Monolith。

後端依照責任適度拆分：

- Models：資料結構與資料完整性。
- Serializers：輸入輸出格式及欄位驗證。
- Services：需求範圍判定、費用計算及狀態轉換。
- Views：HTTP 請求、權限及回應。
- Tests：業務規則、API 與資安測試。

避免為簡單 CRUD 建立沒有實質價值的抽象層。

## 6. 建議專案結構

- backend/
  - config/
  - apps/
    - projects/
    - change_requests/
  - manage.py
  - requirements.txt
- frontend/
  - src/
    - api/
    - components/
    - views/
  - package.json
- docs/
  - PRODUCT_PROPOSAL.md
  - SECURITY.md
  - AI_LOG.md
  - ACCEPTANCE.md
- README.md
- SPEC.md
- .env.example
- .gitignore

上述結構為建議，可依實際開發需求調整，但應保持清楚的模組邊界。

## 7. 資料模型（Data Model）

### User

使用 Django 內建 User Model。

### Project

- id
- owner：Foreign Key → User
- name
- description
- hourly_rate
- created_at
- updated_at

### ScopeItem

- id
- project：Foreign Key → Project
- title
- description
- created_at

### ChangeRequest

- id
- project：Foreign Key → Project
- scope_item：Nullable Foreign Key → ScopeItem
- title
- description
- change_type
- scope_classification
- classification_reason
- estimated_minutes
- hourly_rate_snapshot
- additional_fee
- status
- created_at
- decided_at

必要時可增加決策理由欄位，但不得在 MVP 階段建立過度複雜的版本控制系統。

### 資料完整性要求

- ChangeRequest 關聯的 ScopeItem 必須屬於同一個 Project。
- 金額不可為負數。
- 預估工時不可為負數。
- 費率必須大於零。
- 使用 choices 或 enum 管理狀態與變更類型。
- 已完成決策的變更紀錄不得任意修改。
- 建立 Project 與 ScopeItem 時應確保交易完整性。
- 適合透過資料庫約束實現的規則，應考慮使用 CheckConstraint 等機制。

## 8. 核心業務規則（Business Rules）

本章節為後端實作的最高優先級。

### BR-01：需求範圍判定

CLARIFICATION：

- 必須關聯既有 ScopeItem。
- 判定為 IN_SCOPE。
- 不產生額外費用。

MODIFICATION：

- 必須關聯既有 ScopeItem。
- 判定為 OUT_OF_SCOPE。
- 額外工時必須大於零。

ADDITION：

- 不得關聯既有 ScopeItem。
- 判定為 OUT_OF_SCOPE。
- 額外工時必須大於零。

上述規則是 MVP 的簡化產品假設，不是通用的合約或法律判定標準。

### BR-02：追加費用計算

追加費用 = 預估額外分鐘數 ÷ 60 × 每小時費率。

以新台幣為計價單位，使用 Decimal 避免浮點數精度問題，最終金額四捨五入至整數元。

例如：

- 每小時費率：NT$1,500
- 額外工時：180 分鐘
- 建議追加費用：NT$4,500

所有費用必須由後端計算。

不得信任前端提交的 additional_fee、scope_classification 或 hourly_rate_snapshot。

### BR-03：費率快照

建立 ChangeRequest 時，保存當下的專案費率。

即使未來專案費率調整，既有需求變更紀錄的費用不得因此改變。

MVP 不必提供費率調整介面，但資料模型應能支援此項特性。

### BR-04：狀態轉換

允許以下狀態：

- PENDING
- ACCEPTED
- REJECTED

合法轉換：

- PENDING → ACCEPTED
- PENDING → REJECTED

ACCEPTED 與 REJECTED 為終止狀態。

禁止重複決策或任意逆向轉換。

應由 Service Layer 統一處理狀態轉換，並考慮使用資料庫交易或條件式更新，避免並行請求造成不一致。

### BR-05：專案統計

專案累計追加費用及額外工時，只計算已 ACCEPTED 且屬於 OUT_OF_SCOPE 的需求變更。

PENDING、REJECTED 不得納入已接受的追加費用。

統計結果應由後端提供。

## 9. API 設計（API Design）

採用 RESTful API，統一使用 /api/v1/ 作為前綴。

必要端點：

- GET /api/v1/projects/
- POST /api/v1/projects/
- GET /api/v1/projects/{id}/
- GET /api/v1/projects/{id}/scope-items/
- GET /api/v1/projects/{id}/change-requests/
- POST /api/v1/projects/{id}/change-requests/
- GET /api/v1/change-requests/{id}/
- POST /api/v1/change-requests/{id}/decision/
- GET /api/v1/projects/{id}/summary/

建立 Project 時，可透過 nested input 一併建立原始需求項目。

API 必須具備：

- 清楚的 Request / Response Schema。
- 正確的 HTTP Status Code。
- 欄位驗證與業務規則驗證。
- 可理解的錯誤訊息。
- 一致的錯誤回應格式。
- Authentication 與 Object-level Authorization。
- OpenAPI 文件及 Swagger UI。

禁止直接將任意 Model 欄位暴露為可寫入欄位。

建議以 400 表示輸入錯誤、404 表示不存在或不可存取的資源、409 表示非法狀態轉換。未登入請求依實際 Authentication 機制回傳適當的 401 或 403。

## 10. 前端介面（Frontend）

前端以展示核心流程為目的，不需要完整商業產品等級的 UI。

### 頁面一：專案列表

- 專案名稱
- 每小時費率
- 建立專案
- 進入專案詳細頁面

### 頁面二：專案詳細頁面

- 原始需求清單
- 已接受的追加費用
- 已接受的額外工時
- 需求變更列表
- 新增需求變更入口

### 頁面三：需求變更評估

可使用獨立頁面或 Modal。

- 輸入需求描述。
- 選擇變更類型。
- 選擇關聯的原始需求。
- 輸入預估額外工時。
- 顯示後端回傳的範圍判定與追加費用。
- 執行接受或拒絕操作。

### UI 原則

- 採用簡潔、專業的 SaaS 管理介面。
- 清楚區分 IN_SCOPE 與 OUT_OF_SCOPE。
- 清楚呈現 PENDING、ACCEPTED、REJECTED。
- 具備基本 Loading、Empty、Error State。
- 不使用假資料冒充 API 執行結果。
- 不在前端重複實作完整業務邏輯。

若開發時間不足，應優先保留完整後端及 Swagger 展示，縮減前端功能。

## 11. 資安要求（Security Requirements）

資安為必要驗收項目，不是選配功能。

### SEC-01：Broken Object Level Authorization（BOLA / IDOR）

風險：

攻擊者修改 URL 或 Request Body 中的資源 ID，存取其他使用者的專案及需求紀錄。

防護：

- 所有資源查詢依登入使用者進行限制。
- 驗證 Project、ScopeItem、ChangeRequest 之間的所有權及關聯。
- 不信任前端傳入的 owner 欄位。
- 不因資源 ID 難以猜測而省略權限驗證。

驗證：

建立 User A 與 User B，確認 User B 無法讀取、建立或決策 User A 的需求變更。

此項必須具備實際自動化測試。

### SEC-02：Mass Assignment / Business Logic Tampering

風險：

使用者自行提交費用、費率、判定結果或狀態，繞過業務規則。

防護：

- 明確定義 Serializer 的可寫入欄位。
- 伺服器端計算所有費用與判定結果。
- 狀態只能透過合法的決策 API 變更。

驗證：

提交偽造費用、費率或狀態，確認系統拒絕請求或忽略不允許寫入的欄位，且資料庫結果符合後端規則。

### SEC-03：Injection / XSS

風險：

需求描述等使用者輸入可能包含惡意內容。

防護：

- 使用 Django ORM，避免字串拼接 SQL。
- Vue 使用預設文字插值。
- 不使用 v-html 渲染未經處理的使用者輸入。
- 限制輸入長度及資料型別。

驗證：

輸入包含 HTML、Script 或 SQL 特殊字元的測試內容，確認不會改變查詢語意或造成前端腳本執行。

### SEC-04：CSRF 與敏感資訊管理

- 使用 Session Authentication 時保留 CSRF 防護。
- 不得為了方便開發而全面停用 CSRF。
- 不將正式 Secret Key、密碼或 Token 提交至版本控制。
- 提供 .env.example。
- 僅使用虛構的測試資料。
- 不使用真實客戶合約或個人資料。
- 不將開發伺服器設定描述為正式生產環境設定。

所有資安措施應記錄於 docs/SECURITY.md，包含風險、防護方式、驗證方法及實際結果。

未執行的驗證必須標記為 NOT RUN，不得捏造測試結果。

## 12. 測試與驗收（Testing & Acceptance Criteria）

優先測試業務規則及權限，而非追求測試覆蓋率數字。

### 正常情境

- [ ] 使用者可建立專案及原始需求。
- [ ] 原有需求釐清被判定為 IN_SCOPE，費用為零。
- [ ] 新增需求被判定為 OUT_OF_SCOPE。
- [ ] 180 分鐘、每小時 NT$1,500，正確計算為 NT$4,500。
- [ ] 需求變更可由 PENDING 轉為 ACCEPTED。
- [ ] 需求變更可由 PENDING 轉為 REJECTED。
- [ ] 專案統計僅納入已接受的額外需求。
- [ ] 費率變更不影響既有費用快照。

### 異常情境

- [ ] 拒絕負數工時。
- [ ] 拒絕不合法的費率。
- [ ] 拒絕不合法的變更類型。
- [ ] 拒絕跨專案關聯 ScopeItem。
- [ ] 拒絕缺少必要關聯的需求變更。
- [ ] 拒絕額外需求的零工時。
- [ ] 拒絕非法狀態轉換。
- [ ] 拒絕重複決策。
- [ ] 未登入者無法操作受保護 API。
- [ ] 使用者無法存取其他使用者的專案。
- [ ] 無法透過 Request Body 操控後端計算的金額。

至少提供一組完整的端對端核心流程驗收紀錄，包含操作步驟、預期結果與實際結果。

## 13. Demo 資料（Seed Data）

提供可重複執行的 Django Management Command，例如：

python manage.py seed_demo

測試專案：

「某電商網站開發專案」

每小時費率：NT$1,500。

原始需求：

- Email 與密碼登入
- 商品列表與搜尋
- 訂單列表

需求變更案例：

案例 A：調整登入欄位提示文字，且未增加原始約定範圍。

預期：IN_SCOPE，追加費用 NT$0。

案例 B：新增 Google OAuth 登入，預估 240 分鐘。

預期：OUT_OF_SCOPE，追加費用 NT$6,000。

案例 C：新增訂單 Excel 匯出，預估 180 分鐘。

預期：OUT_OF_SCOPE，追加費用 NT$4,500。

另建立第二位測試使用者，以驗證跨帳號資源存取防護。

Seed Command 應具備可重複執行性，不應因重複執行而無限制新增資料。

## 14. AI 協作開發規範（AI Collaboration）

AI Agent 必須遵守以下原則：

1. 開始前先檢查既有 Repository、相依套件與環境。
2. 提出簡短實作計畫及重要技術決策，再依計畫執行。
3. 以可執行、可測試的增量方式開發。
4. 優先完成核心流程，不擅自增加非必要功能。
5. 不使用不存在或未確認的套件 API。
6. 不為了通過測試而移除必要驗證或弱化安全措施。
7. 不覆寫使用者既有且與任務無關的程式碼。
8. 遇到重要需求歧義時，記錄假設；若涉及產品核心或不可逆操作，先詢問使用者。
9. 完成每個重要階段後執行相關測試。
10. 不宣稱未執行的測試已通過。
11. 不將 AI 生成內容直接視為正確答案。
12. 保持程式碼容易理解，使開發者能在面試時解釋設計原因。

### AI 協作紀錄

建立 docs/AI_LOG.md，記錄：

- 使用的 AI 工具。
- 2～3 段具有代表性的實際 Prompt。
- AI 提出的方案。
- 產出涉及的程式碼或設計。
- 驗證方式與實際結果。
- 發現的錯誤或風險。
- 待人工確認的技術決策。
- 採納、修正或拒絕的原因。
- AI 協助節省的工作及估計時間。

不得代替開發者捏造人工審查、採納理由或節省時間。

## 15. 產品與市場驗證文件

建立 docs/PRODUCT_PROPOSAL.md，作為初試產品提案的基礎，控制在約 1～2 頁的內容量。

應包含：

- 目標使用者及問題情境。
- 目前的替代解決方式。
- 至少兩項競品或替代方案。
- ScopeGuard 的差異化。
- 核心價值與 MVP 範圍。
- 首批客戶的取得方式。
- 收費模式與價格假設。
- 上線成本及營運風險。
- 首月三個里程碑。
- 7～14 天的市場驗證計畫。
- 驗證成功門檻與失敗後的調整方向。

可將試算表搭配通訊軟體、Notion 或 Jira 等工具列為待研究的替代方案。

涉及競品功能、價格及市場數據時，應由開發者確認可靠來源。不得捏造市場訪談、競品限制或驗證結果。

## 16. 開發優先級與時間分配

總開發時間以 240 分鐘為上限目標。

### Phase 1：基礎建置（20 分鐘）

- 初始化專案。
- 建立資料模型。
- 設定 Django REST Framework。
- 建立 Migration。

### Phase 2：核心後端（65 分鐘）

- 專案及原始需求 API。
- 需求變更 API。
- 範圍判定。
- 費用計算。
- 狀態轉換。
- 專案統計。

### Phase 3：資安與測試（40 分鐘）

- Authentication。
- Object-level Authorization。
- 業務規則測試。
- 異常情境測試。
- 資安測試。

### Phase 4：前端展示（45 分鐘）

- 專案列表。
- 專案詳細頁。
- 需求變更表單。
- 評估結果與狀態操作。

### Phase 5：文件與驗收（40 分鐘）

- README。
- Seed Data。
- Swagger。
- 資安紀錄。
- AI 協作紀錄。
- 產品提案。
- 實際執行驗收。

### Buffer（30 分鐘）

用於處理環境問題、Bug Fix、人工審查及展示準備。

時間不足時，優先縮減前端樣式及非必要操作介面，不得犧牲核心業務規則、權限驗證與測試。

## 17. 交付要求（Deliverables）

- [ ] 可啟動的後端專案。
- [ ] 可操作的輕量前端，或完整 Swagger 展示。
- [ ] 資料庫 Migration。
- [ ] 可重現的 Demo 資料。
- [ ] 自動化測試。
- [ ] OpenAPI / Swagger 文件。
- [ ] README.md。
- [ ] docs/PRODUCT_PROPOSAL.md。
- [ ] docs/SECURITY.md。
- [ ] docs/AI_LOG.md。
- [ ] docs/ACCEPTANCE.md。
- [ ] .env.example。
- [ ] .gitignore。

README 至少包含：

- 專案介紹。
- 技術架構。
- 環境需求。
- 安裝與啟動步驟。
- Migration 與 Seed Data 指令。
- 測試執行方式。
- Demo 操作流程。
- 重要技術決策及取捨。
- 已知限制與未完成功能。

## 18. Definition of Done

專案完成的定義不是「所有程式碼都已生成」，而是：

- 可以依照 README 從乾淨環境啟動。
- 核心業務流程可以實際操作。
- 需求判定、費用計算及狀態轉換符合規格。
- 具備正常與異常情境測試。
- 至少一項資安防護已實際驗證。
- 文件與實際程式行為一致。
- 已知限制與模擬範圍均有明確揭露。
- 開發者可以解釋資料模型、API、業務規則、資安設計及技術取捨。

完成後，請提供實作摘要、重要檔案位置、實際測試結果、已知問題、規格偏差及需要人工確認的事項。

**核心原則：以最少的必要複雜度，交付具備完整業務價值、安全性與可驗證性的 MVP。**