# ScopeGuard MVP 待辦

> 位置：基準、工時、費率及 4 小時展示方案已確認。兩個本機 repo 已初始化，後續分支與 commit 由使用者操作。下一個實作項目為建立產品 venv 與後端相依。

初始化驗證：兩處 `git status --short --branch` 均回報 `No commits yet on main`，`git remote get-url origin` 分別指向指定的規劃與產品 GitHub repo。產品 Git 忽略規則已檢查 5 個應忽略路徑及 2 個可追蹤路徑。

下列皆為預定工作。結果欄於實際執行時附指令、摘要與狀態，當前產品驗證為 **NOT RUN**。相對路徑以產品 repo 為準，業務檔案簡寫相對於 `backend/scopeguard/`。時間與完整驗收劇本見 [計畫](plan.md)。

| 完成 | 任務與相依 | 主要檔案 | 驗收與驗證 |
|---|---|---|---|
| [ ] | 1. 啟動環境與相依 | backend/requirements.txt、backend/manage.py、backend/config/settings.py、.env.example、.gitignore | venv 安裝及 pip check 通過，範例僅含設定說明；後端可用指定 settings 載入 |
| [ ] | 2. 模型與資料庫；依 1 | models.py、migrations/__init__.py、migrations/0001_initial.py、backend/config/urls.py、backend/config/settings.py | check、migrate、makemigrations --check --dry-run 通過，空 DB 上建出 owner 與三張業務表的外鍵及檢查約束 |
| [ ] | 3. 建立與讀取原始基準；依 2 | serializers.py、services.py、views.py、backend/config/urls.py、tests/test_projects.py | test_projects 驗 201、原子性、唯讀基準、擁有者清單及詳情 |
| [ ] | 4. 評估變更；依 3 | services.py、serializers.py、views.py、backend/config/urls.py、tests/test_evaluation.py | test_evaluation 覆蓋三種類型、必要關聯、工時與費率邊界、四捨五入及快照；新增後可從列表與明細讀回 |
| [ ] | 5. 決策及統計；依 4 | services.py、views.py、serializers.py、backend/config/urls.py、tests/test_decisions.py | test_decisions 驗首次成功、重送與逆轉 409、decided_at 穩定、兩連線同時決策；空摘要及混合狀態加總皆符 BR-05 |
| [ ] | 6. 驗證 API 權限與錯誤格式；依 3–5 | views.py、serializers.py、exceptions.py、backend/config/settings.py、tests/test_security.py | test_security 覆蓋九項操作的未登入與跨帳號結果、同 owner 跨專案、禁止欄位、文字往返、登入及寫入 CSRF；核對 DB 與錯誤 schema |
| [ ] | 7. 本機示範資料；依 4–5 | management/__init__.py、management/commands/__init__.py、management/commands/seed_demo.py、tests/test_seed.py | seed_demo 連跑兩次比對專用資料筆數及金額，再驗已決策紀錄不被重設 |
| [ ] | 8. 完成登入至 Swagger 的操作路徑；依 6–7 | backend/config/urls.py、backend/config/settings.py、views.py、serializers.py | 驗證 OpenAPI schema，列出九項操作；一般帳號從登入頁回到 Swagger，實際建立與決策並記錄結果 |
| [ ] | 9. 工程文件與乾淨環境驗收；依 6–8 | README.md、docs/SECURITY.md、docs/ACCEPTANCE.md | 依 README 從新環境啟動、重跑測試，對照 §12 與 SEC-01～04，記錄瀏覽器文字顯示與真實端對端結果 |
| [ ] | 10. 完成提案及協作紀錄；自 1 起累積素材 | docs/PRODUCT_PROPOSAL.md、docs/AI_LOG.md | 對照工單 §14–15 全項；查核至少兩個替代方案及資料來源，估計與實績分列 |
| [ ] | 11. 依預算選擇 Vue，或記錄 Swagger 交付；依 8–10 | 若做 Vue：frontend/package.json、frontend/package-lock.json、frontend/index.html、frontend/vite.config.js、frontend/src/main.js | 3 小時版確認 Swagger 實操紀錄。4 小時版達門檻才建立 Vue，以 npm.cmd ci、npm.cmd run build 驗安裝與代理設定，另以瀏覽器登入走通代理 |
| [ ] | 12. 展示及最終複驗；依 9–11 | 若做 Vue：frontend/src/App.vue、frontend/src/api.js；驗收更新 README.md、docs/SECURITY.md、docs/ACCEPTANCE.md | Vue 如交付需能完成建立、評估、決策、摘要及基本畫面狀態；依選定介面重跑完整驗收、後端全測與可用的 build，列實際結果及未完成項 |

**S 模式 checkpoint**

- [ ] 2 後核對 migration 與環境版本，記下實際建立的版本庫基線。
- [ ] 4 後核對一筆完整報價及一筆拒絕案例，確認測試涵蓋資料庫結果。
- [ ] 6 後複核兩位使用者、工時／金額、終態、摘要與 CSRF 的證據。
- [ ] 8 後核對 seed 的兩次結果與 Swagger 的真實 Session 寫入。
- [ ] 10 後核對必要文件、完整驗收與剩餘工時，決定是否進入 Vue。
- [ ] 12 後依工單 §17–18 逐項驗收，記錄規格偏差，依核可的 Git 規則收尾。
