# ScopeGuard 維護與登出任務

> 位置：T1–T12 已驗收，停點 E 經使用者確認後完成歸檔。

[實作計畫](plan.md) · [規格索引](SPEC.md) · [共用驗收指令](SPEC.md#共用驗收指令)

下列程式與交付文件路徑以產品 repo 為準。後端指令在 `backend/` 執行，前端指令在 `frontend/` 執行。並行測試用檔案型的獨立 SQLite。

## T1 原始基準寫入 API

- [x] **完成 T1**
  - [x] **驗收** 以擁有者身分 PATCH 未引用的基準得 200，DELETE 得 204。已引用或最後一項不可依規則刪除，寫入失敗保持原有資料。
  - [x] **驗收** 驗證錯誤欄位 400、跨專案及跨帳號 404、未登入或缺 CSRF 403，以及兩條連線下的最後一項與評估引用保護。
  - [x] **驗證** `& ..\.venv\Scripts\python.exe -B manage.py test scopeguard.tests.test_baseline_maintenance scopeguard.tests.test_projects scopeguard.tests.test_evaluation --noinput` 通過 23/23。全套通過 54/54，migration 檢查回 `No changes detected`，OpenAPI 11 個操作、零警告。
  - 先新增測試，未接寫入路由時回 404。實作後兩連線同時刪除最後兩項得 204／409。先刪除再嘗試建立引用得 204／400，先建立引用再嘗試刪除得 201／409，資料庫關聯及最後一項保持有效。

**相依** 現有專案與評估流程  
**檔案** `backend/config/settings.py`、`backend/config/urls.py`、`backend/scopeguard/services.py`、`backend/scopeguard/views.py`、`backend/scopeguard/tests/test_baseline_maintenance.py`  
**尺寸** M（5 檔）

## T2 Vue 基準維護

- [x] **完成 T2**
  - [x] **驗收** 專案詳情可直接開啟編輯，刷新仍保留修改；刪除顯示名稱，取消保留，確認後更新列表。
  - [x] **驗收** 已引用及最後一項顯示對應限制，舊畫面的 409 顯示原因並重讀。現有建立和決策仍可送出。
  - [x] **驗證** `npm.cmd run build` 成功。獨立 Chrome 設定檔及專用 SQLite 的建置版實跑，修改回 200，重新整理仍有新標題及原說明。取消刪除未送出請求，確認後回 204 且清單剩一項，保留編輯入口。另一分頁建立引用後，舊畫面的編輯回 409 並重讀為唯讀。
  - 現有建立專案、建立評估與決策實跑分別得 201／201／200。320 px 畫面無水平溢出，無 JavaScript 例外。獨立瀏覽器、後端、預覽和專用資料均已清理。
  - 既有 Vite 預覽的 CLI 鎖阻擋第二個預覽。改用程式化預覽與獨立測試埠，完成上述建置版驗收。

**相依** T1  
**檔案** `frontend/src/App.vue`、`frontend/src/api.js`、`frontend/src/components/BaselinePanel.vue`  
**尺寸** M（3 檔）

## 停點 A

- [x] T1、T2 的測試與建置通過，保存由 Vue 操作的請求及實際結果。產品差異限於兩項列出的八個檔案，`git diff --check` 通過，新增程式行未命中規劃用語。
- [x] 使用者已確認，接續 T3。

## T3 待決評估編輯 API

- [x] **完成 T3**
  - [x] **驗收** 局部修改回 200。三種變更類型套用既有驗證，分類與費用依原快照重算，ID、建立時間與決策狀態正確。
  - [x] **驗收** 欄位及關聯錯誤回 400，未登入或缺 CSRF 回 403，跨帳號回 404，已決策回 409。並行編輯與決策的資料與回應一致。
  - [x] **驗證** `& ..\.venv\Scripts\python.exe -B manage.py test scopeguard.tests.test_evaluation scopeguard.tests.test_decisions scopeguard.tests.test_security --noinput` 通過 26/26。全套 59/59，migration 檢查回 `No changes detected`，OpenAPI 12 個操作、零警告。上一停點的 Vue 建置已重跑通過。
  - 新測試在接上 PATCH 前回 405。將時薪現值改為 NT$2,000，修改原評估到 240 分鐘後依快照 NT$1,500 計得 NT$6,000。決策先讀到 NT$4,500，另一連線提交編輯後才完成決策，回應、重讀與已接受摘要均為 NT$6,000。

**相依** T1、T2  
**檔案** `backend/scopeguard/services.py`、`backend/scopeguard/views.py`、`backend/scopeguard/tests/test_evaluation.py`、`backend/scopeguard/tests/test_decisions.py`、`backend/scopeguard/tests/test_security.py`  
**尺寸** M（5 檔）

## T4 Vue 評估編輯

- [x] **完成 T4**
  - [x] **驗收** 待決卡片可開啟已帶入舊值的編輯表單，儲存後顯示更新的類型、關聯及報價。取消保留原值，已決策卡片保持唯讀。
  - [x] **驗證** `npm.cmd run build` 成功。建置版在獨立 Chrome 與專用 SQLite 驗證帶入舊值、修改得 200、刷新後維持 NT$6,000／240 分鐘。取消未送出 PATCH，轉為修改既有需求後顯示基準關聯與引用保護。
  - 另一分頁完成決策後，舊編輯表單得 409 並重新讀取終態，保留該筆 180 分鐘與摘要 NT$4,500。新建評估回 201，無 JavaScript 例外，驗收程序及資料已清理。

**相依** T3  
**檔案** `frontend/src/App.vue`、`frontend/src/api.js`  
**尺寸** S（2 檔）

## 停點 B

- [x] T3、T4 的測試與建置通過，保存快照、並行決策及 Vue 實測證據。產品差異均在停點 A、B 的核可檔案內，`git diff --check` 通過，新增程式行未命中規劃用語。
- [x] 使用者已確認，接續 T5。

## T5 待決評估刪除 API

- [x] **完成 T5**
  - [x] **驗收** 待決 DELETE 回 204，再讀或再刪回 404。已決策回 409，跨帳號回 404，缺少 Session 或 CSRF 回 403。
  - [x] **驗收** 並行刪除及決策的順序合法，資料與摘要正確。刪除唯一引用後，基準維護依剩餘筆數判斷。
  - [x] **驗證** `& ..\.venv\Scripts\python.exe -B manage.py test scopeguard.tests.test_evaluation scopeguard.tests.test_decisions scopeguard.tests.test_security scopeguard.tests.test_baseline_maintenance --noinput` 通過 36/36。全套 61/61，migration 檢查回 `No changes detected`，OpenAPI 13 個操作、零警告。上一停點的 Vue 建置已重跑通過。
  - 新測試在支援 DELETE 前回 405。兩連線並行時，刪除先完成得 204／404，摘要 0 元／0 分鐘；決策先完成得 409／200，原決策時間與摘要 NT$4,500／180 分鐘維持。最後一筆引用移除後，基準可編輯，最後一項仍受刪除保護。

**相依** T3、T4  
**檔案** `backend/scopeguard/services.py`、`backend/scopeguard/views.py`、`backend/scopeguard/tests/test_evaluation.py`、`backend/scopeguard/tests/test_decisions.py`、`backend/scopeguard/tests/test_security.py`  
**尺寸** M（5 檔）

## T6 Vue 評估刪除

- [x] **完成 T6**
  - [x] **驗收** 待決卡片提供指名確認的刪除入口。取消保留，確認後從列表移除，刷新仍正確，基準的可用操作跟著更新。舊頁遇到 409 時讀回終態。
  - [x] **驗證** `npm.cmd run build` 成功。建置版在獨立 Chrome、專用 SQLite 實測取消未送出 DELETE，確認後回 204。刷新後仍不見該筆，基準最後一筆引用移除後恢復維護操作，既有摘要維持 NT$1,500／60 分鐘。
  - 另一分頁決策後，舊分頁 DELETE 回 409 並重讀終態與摘要 NT$6,000／240 分鐘。Vue 編輯與新建流程複驗通過，無 JavaScript 例外，驗收程序及資料已清理。

**相依** T5  
**檔案** `frontend/src/App.vue`、`frontend/src/api.js`  
**尺寸** S（2 檔）

## 停點 C

- [x] T5、T6 的測試與建置通過，保存刪除後重讀、並行決策及摘要結果。產品差異均在停點 A 到 C 的核可檔案內，`git diff --check` 通過，新增程式行未命中規劃用語。
- [x] 使用者已確認，接續 T7。

## T7 Session 登出 API

- [x] **完成 T7**
  - [x] **驗收** 已登入且 CSRF 有效的 POST 回 204，原 Session 後續讀取受保護端點回 403。其他 Session 仍可操作。
  - [x] **驗收** 缺少有效 CSRF 的 POST 回 403，已登入的 GET 回 405，兩者均保留原登入。登入與既有 Session 路徑保持可用。
  - [x] **驗證** `& ..\.venv\Scripts\python.exe -B manage.py test scopeguard.tests.test_security --noinput` 通過 10/10。全套 62/62，migration 檢查回 `No changes detected`，OpenAPI 14 個操作、零警告。上一停點的 Vue 建置已重跑通過。
  - 新測試在接上登出路由前回 404。接上後以兩份工作階段驗證有效 POST 移除資料庫中的目前 Session，原工作階段回 403，另一份仍可讀取專案。缺少或沿用舊 CSRF 與 GET 均不影響原工作階段。

**相依** 依核可順序在 T6 後執行，技術上只依賴現有 Session  
**檔案** `backend/config/urls.py`、`backend/scopeguard/views.py`、`backend/scopeguard/tests/test_security.py`  
**尺寸** M（3 檔）

## T8 Vue 頁首登出

- [x] **完成 T8**
  - [x] **驗收** 登入後可在頁首登出。成功後回到登入提示，刷新、返回、延遲回應或切換帳號均不顯示原帳號資料。CSRF 或網路失敗有可理解的回饋。
  - [x] **驗證** `npm.cmd run build` 成功。兩個隔離 Chrome 設定檔與新建 SQLite 實測頁首登出回 204，暫停在回應階段的原帳號詳情 GET 已取消。刷新後受保護 GET 回 403，返回仍顯示登入。獨立的 A 工作階段維持登入，同一 Vue 入口登入 B 後只見自己的專案，直接讀 A 的專案回 404。
  - 模擬登出網路失敗，Vue 保留畫面並提示重試。停用兩個測試 Chrome 與專用伺服器，清理測試資料。

**相依** T7  
**檔案** `frontend/src/App.vue`、`frontend/src/api.js`  
**尺寸** S（2 檔）

## T9 整合驗收與交付文件

- [x] **完成 T9**
  - [x] **驗收** 用一般帳號在建置版 Vue 走完五種操作，並確認既有報價、摘要、終態及帳號隔離。交付文件能從乾淨環境重現流程。
  - [x] **驗證** 全套測試 62/62，migration `No changes detected`，OpenAPI 14 個操作且零警告，Vue 建置成功。空白 SQLite 完成 migration 及 `seed_demo`。整合實測基準 PATCH 200、DELETE 204，待決評估 PATCH 200、DELETE 204，接受後摘要維持 NT$6,000／240 分鐘。登出 204，換帳號後直接讀 A 的專案回 404。
  - 已更新產品 README、驗收紀錄與資安文件，連結與實測數據複核通過。其他瀏覽器、正式部署與 MySQL 標記 NOT RUN。

**相依** T1–T8  
**檔案** `README.md`、`docs/ACCEPTANCE.md`、`docs/SECURITY.md`  
**尺寸** M（3 檔）

## 停點 D

- [x] T7–T9 的驗收均有實測證據，未跑的項目標記 NOT RUN。產品差異限於核可的 14 個檔案，`git diff --check` 通過，新增程式行未命中規劃用語。
- [x] 依使用者要求，新增原始基準納入同一份計畫，收尾移至停點 E。

## T10 既有專案新增基準 API

- [x] **完成 T10**
  - [x] **驗收** 專案擁有者 POST 標題及選填說明，回 201。專案詳情與基準清單均能讀到新項目，原有基準、評估及摘要保留。
  - [x] **驗收** 無效或未列欄位回 400，跨帳號或不存在專案回 404，未登入或缺少有效 CSRF 回 403。原本建立專案及基準修改、刪除規則通過回歸。
  - [x] **驗證** `& ..\.venv\Scripts\python.exe -B manage.py test scopeguard.tests.test_projects scopeguard.tests.test_baseline_maintenance scopeguard.tests.test_security --noinput` 通過 29/29。全套 65/65，migration 回 `No changes detected`，OpenAPI 15 個操作、零警告。上一停點的 Vue 建置複跑通過。
  - 新測試實作前回 405，實作後回 201。前後比對既有評估的內容、決策時間與摘要，均保留。

**相依** 已完成 T1、T2 及停點 D  
**檔案** `backend/scopeguard/views.py`、`backend/scopeguard/tests/test_projects.py`、`backend/scopeguard/tests/test_baseline_maintenance.py`、`backend/scopeguard/tests/test_security.py`  
**尺寸** M（4 檔）

## T11 Vue 新增原始基準

- [x] **完成 T11**
  - [x] **驗收** 既有專案的原始基準區顯示「新增基準項目」。取消保留清單，欄位錯誤保留輸入，儲存成功後顯示新項目。刷新後仍可查看，新增或編輯評估可從基準選單選取新項目。
  - [x] **驗證** `npm.cmd run build` 成功。建置版使用一般帳號驗證取消與空白標題未送出 POST；只填空格回 400 並保留說明。改正後回 201，刷新可看到新舊基準及原本的已接受摘要。用新項目建立釐清評估後，該基準受到引用保護。

**相依** T10  
**檔案** `frontend/src/components/BaselinePanel.vue`、`frontend/src/App.vue`、`frontend/src/api.js`  
**尺寸** M（3 檔）

## T12 回歸驗收與交付文件

- [x] **完成 T12**
  - [x] **驗收** 使用專用資料庫走完新增功能，核對停點 D 的基準維護、評估維護和登出流程。README 的 Vue 操作步驟與驗收、資安紀錄均涵蓋新增入口。
  - [x] **驗證** 後端 65/65、migration 無變更、OpenAPI 15 個操作與零警告、Vue 建置成功。兩個獨立 Chrome 設定檔與專用 SQLite 完成基準新增、編輯、刪除、評估編輯與刪除，以及登出和換帳號。已接受摘要維持 NT$6,000／240 分鐘，B 直接讀取 A 的專案回 404，無 JavaScript 例外。測試程序及資料已清理。
  - 三份交付文件及本機連結複核通過，產品差異共 15 檔，均在核可範圍。 `git diff --check` 通過，新增程式行未命中規劃用語。

**相依** T10、T11  
**檔案** `README.md`、`docs/ACCEPTANCE.md`、`docs/SECURITY.md`  
**尺寸** M（3 檔）

## 停點 E

- [x] T10–T12 有實測證據，已核對變更範圍與交付文件。
- [x] 使用者已確認，專案狀態與六份工作檔已更新並歸檔。
  - 收尾複跑全套後端測試 65/65、Vue 建置成功、migration 檢查無變更，OpenAPI 15 個操作且零警告。產品差異檢查通過，新增程式行未命中規劃用語。
