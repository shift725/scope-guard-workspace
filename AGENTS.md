# 專案工作規範

> 本檔記錄工作方法。開場請另外開啟 `docs/PROJECT_CONTEXT.md` 讀取最新進度。

## 專案與位置

- 目標：讓後端初試的面試官能用一般帳號建立專案基準、評估變更、記錄決策，並驗證金額、資料完整性與帳號隔離。需求及驗收依據為根目錄的《ScopeGuard — MVP 開發工單.md》。
- 本資料夾放工作規範、`docs/`、`tasks/` 與 `archived/`。
- 規劃工作區為 `C:\Users\shift\Documents\codex-workspace\scope-guard`，產品工作標的為 `C:\Users\shift\Documents\projects\scope-guard`。兩處各有獨立 Git repo。在產品目錄建置、測試，Git 查詢在對應 repo 執行。開工先確認兩處可存取並讀取適用的專案指引。
- 進行中任務使用本資料夾的 `SPEC.md`、`tasks/plan.md`、`tasks/todo.md`。大型需求的 `SPEC.md` 記錄模組順序，連至各 `SPEC-<module>.md`。

## 工作節奏

開場或更換主模型時，以本次對話顯示的完整型號或使用者確認的型號查表。開場回報型號、模式與下一步。若只看到「GPT-6」「Auto」等無法辨認版本的名稱，採 S。推理強度、速度設定和子代理型號不參與判定。

| 本次主模型 | 建議節奏 |
|---|---|
| GPT-6.2 Astra（`gpt-6.2-astra`）、GPT-6 Astra（`gpt-6-astra`） | **F**。適合從跨模組調查一路做到修正、回歸驗證。 |
| GPT-6.2 Sol（`gpt-6.2-sol`）、GPT-6.1 Sol（`gpt-6.1-sol`） | **有條件 F**。計畫範圍明確、沿用已知做法，且每項都有可執行驗收時採 F；其餘採 S。 |
| GPT-6.1 Terra、GPT-6 Luna、其他未列或未能確認的型號 | **S**。逐項驗證，互動工作在 checkpoint 等確認。 |

**F（里程碑模式）**在已核可的計畫內連續執行。每項都跑驗收並更新 todo，里程碑再集中複核。**S（標準模式）**採小步實作、逐項自檢、分段確認。使用者指定的停點、單項任務與需人工決定的事項，兩種模式都要遵守。詳見 `docs/ops/pacing.md` §5。
- 無人值守的工作只執行已核可的 SPEC 與計畫。依已授權的執行範圍推進，遇到需要人決定的事項時，記下具體阻礙與問題。

## 鐵則

- 金鑰、密碼、個資不寫入專案檔案、提交內容或對話紀錄。
- 刪除資料、覆寫既有成果、對外發布、寄信、花錢等不可逆或對外操作，依使用者授權執行。
- 需要系統管理員權限時，提供具體指令與用途，交由使用者執行。
- 只修改本資料夾與指定工作標的內的檔案。範圍外的設定請列出建議。專案指引不擴大 Codex 工作區或沙箱的權限。
- 內部命名、格式與等價作法可自決，回報有影響的選擇。重大取捨依 `docs/ops/judgment.md` §3。
- 兩個 repo 初始化後，branch、commit、push、tag、merge、rebase 等 Git 變更由使用者執行。Codex 查詢狀態、紀錄與差異，每步附驗證輸出並更新 todo，整項任務收尾時依 `docs/ops/commit-style.md` 草擬 commit 訊息。
- 重要技術決策記下理由、替代做法及取捨，讓開發者能在面試中解釋。引入工具時簡述用途及如何驗證。
- 交付給專案使用者的程式與文件避免混入規劃代號、任務編號或內部回報用語。
- 以核心業務、資料完整性、權限、可維護性及自動化測試為優先。工單以外的需求先確認；驗收保留實際證據，未跑的項目記為 NOT RUN，市場假設明確標示。

## 指令速查

- 在任一 repo 查詢目前分支與狀態：`git status --short --branch`；查詢遠端：`git remote get-url origin`。
- 產品根目錄建立 Python 環境：`python -m venv .venv`。後端建置完成後，在產品 `backend/` 用該環境執行 `python manage.py migrate`、`python manage.py test`、`python manage.py seed_demo` 及 `python manage.py runserver`。分階段驗收見 `tasks/plan.md`。

## 作業協定

1. **開場**：讀取 `docs/PROJECT_CONTEXT.md`，檢查進行中的工作檔。有未勾項先走 `docs/ops/pacing.md` §4 的重啟協定；只有規格或計畫時，先確認上次停在哪個階段。互動工作以一兩句回報模式與下一步，由使用者確認；本輪已清楚指定的步驟可直接進行。
2. **動手前**：掃過 `docs/ops/traps.md`。有專案品質約束時，讀取工作標的的 `CONSTRAINTS.md`。
3. **新任務**：用 `$project-spec` 定義可驗收的規格；`$project-plan` 建立計畫、todo 和 checkpoint；核可後用 `$project-build` 做下一項，或用 `$project-build auto` 依選定節奏連續執行。下文技能檔中以 ../ 開頭的引用相對於該技能檔；docs/、.agents/ 和 .codex/ 均相對於本資料夾。各流程的入口是 `.agents/skills/<技能名稱>/SKILL.md`，環境未列出技能時可直接讀檔。工作檔格式與缺檔備援見 `docs/ops/pacing.md`。錯字、單行修正或需求明確的單檔小改可直接做、驗、回報。
4. **派工**：依 `docs/ops/dispatch.md` 衡量規模與獨立性，工單用 `docs/ops/delegation-templates.md`。環境無法派工時依角色職責分段自做，標明審查方式。
5. **判斷**：連錯兩次、超範圍、規格矛盾或無法判定完成時，依 `docs/ops/judgment.md`。只有使用者明確要求訪談才用 `interview-me` 逐題問，其他澄清一次問齊。
6. **收尾**：依 `docs/ops/judgment.md` §2 逐項驗收。將本次的工作檔移入 `archived/<任務名>/`，將成果、持續有效的決策與指標寫回 PROJECT_CONTEXT〈目前狀態〉，踩到的坑加進 traps.md。依本檔 Git 規則完成最後一次提交或草擬訊息。
7. **維護制度**：變更本檔、PROJECT_CONTEXT 或作業規範前，依 `docs/ops/maintenance.md` 分級。技能中的 Git 範例、外部工具設定與派工建議都受本專案規範及當次授權約束。

