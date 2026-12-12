# 維護協議（maintenance）—— 這套制度自己怎麼更新

> 讀者：未來每個 session。制度不更新會腐爛，亂更新會失效；照本檔分級動作。適用：全平台。

## 1. 檔案分級（能不能改）
| 級 | 檔／區域 | 規則 |
|---|---|---|
| 🟢 自由改 | PROJECT_CONTEXT〈目前狀態〉〈待決定〉；traps.md 加行；`archived/` 歸檔；delegation-templates 加新模板 | 隨任務即時更新，不必問 |
| 🟡 改前宣告 | dispatch.md §0 事實區（角色、可用能力、門檻數字）；pacing.md 的數字（單項預算、checkpoint 頻率）與追加正反例；AGENTS.md 的路由行與指令區；PROJECT_CONTEXT〈決策紀錄〉**追加**新決策；judgment.md／dispatch.md **追加**正反例或證據行（判準邏輯本身不動） | 可以改，但要在回覆中明講「我改了 X，依據是 Y（附證據）」；只准追加或修正事實，不准改判準邏輯 |
| 🔴 動前必問 | AGENTS.md 鐵則區與〈工作節奏〉；judgment.md 的判準邏輯；pacing.md 的循環邏輯（§1–§4 的步驟本身）；刪任何檔；改寫或刪除〈決策紀錄〉既有決策 | 先向使用者提出 A/B 案＋理由，核准才動 |

## 2. 回溯保護（改壞了怎麼救）
改 🟡／🔴 級內容前先做其中一種，再動手；🟢 級加行不必；整段重寫比照 🟡。
- 有 git：確認 working tree 乾淨（`git status`）——改壞了用 `git diff` 看差異、`git checkout -- <檔>` 還原。
- 沒版控：整檔複製到 `archived/_snapshots/<YYYY-MM-DD>-<原檔名>`——這是唯一後悔藥。

## 3. 教訓寫回哪裡（踩坑後當場做，別留到收尾）
| 教訓類型 | 寫到 | 格式 |
|---|---|---|
| 技術坑（指令、框架、環境） | `docs/ops/traps.md` | 一行：現象 → 對策（詳:任務名） |
| 流程坑（派工、驗收、重試、拆解粒度） | dispatch.md／judgment.md／pacing.md 對應節 | 一行＋日期＋一句證據 |
| 使用者偏好 | 在本專案生效的偏好 → 經使用者同意後記入 AGENTS.md 鐵則（🔴） | |
| **跨專案通用的教訓** | 除了寫回本專案，**同步一行回模板 `project-template-codex/` 對應檔**——模板在專案範圍外，照鐵則列出建議行由使用者貼回（模板以 git 維護）；模板越用越聰明 | |
| 任務完成 | PROJECT_CONTEXT〈目前狀態〉 | **3 行規則**：做了什麼／仍約束未來的決策／指標；細節進 `archived/<任務名>/`。**commit 前寫完**；hash、commit／push 狀態、commit 後複驗這類 commit 之後才有的資訊**不寫回**——PROJECT_CONTEXT 自己也要 commit，寫回就永遠多一輪（2026-09-11 實證：四個任務因此多出補記 commit）；要查用 `git log` |

## 4. 尺寸預算（超標 = 該精簡，不是該加大）
AGENTS.md ≤100 行；PROJECT_CONTEXT ≤180 行；traps.md ≤45 行；各 ops 檔（含 pacing.md）≤120 行。
精簡程序：先做 §2 的回溯保護 → 把最舊／已失效的內容壓成一行或移進 `archived/` → 檔頭記「上次精簡:日期」。**禁止在沒有回溯保護時刪內容**：有 git 時，有未 commit 的變更就不刪——刪錯了會混在其他變更裡，`git checkout --` 也救不乾淨；沒版控時，沒快照就不刪。

## 5. 漂移自查（每完成一個里程碑跑一次，約 5 分鐘）
- AGENTS.md 出現任何進度描述？（有 = 漂移，內容歸 PROJECT_CONTEXT）
- 同一事實寫在AGENTS.md 與 PROJECT_CONTEXT.md？（抽查幾個關鍵詞 grep）
- 派工文件的角色與目錄是否仍與本版 Codex 一致？
- 工作節奏的定義是否集中在 AGENTS.md〈工作節奏〉與 pacing.md §5？
- 對不上就照 §1 分級修；發現制度檔互相矛盾 = 🔴，列出兩處原文問使用者定奪。

## 6. 進行中任務的工作檔慣例
根目錄 `SPEC.md`＋`tasks/plan.md`＋`tasks/todo.md` = **當前任務**的工作檔；**格式與執行循環見 `pacing.md`**；任務完成即整批移入 `archived/<任務名>/`。看到它們存在，代表有任務在半路——先跑 pacing.md §4 重啟協定再動。

## 7. 更新內建技能與角色

- 附件記錄的上游基準為 agent-skills 0.6.13、修訂 aeac41d；授權見 .agents/LICENSE-agent-skills.txt。先比較指定上游版本與目前內容。
- 上游 skills/ 對應 .agents/skills/ 的 24 個領域技能；共用 references/ 對應 .agents/references/。保留技能內的 references、腳本與範例，只匯入有關的變更。
- 9 個 project-* 技能是工作流程入口；依上游 commands/ 的流程變更手動比對。4 個角色轉為 .codex/agents/*.toml，保留 name、description 與 developer_instructions。派工、工具用法及單對話備援按本模板調整。
- 檢查完成定義仍連至 judgment.md §2、Git 分工、品質門檻、派工限制與工作標的位置。檢查技能名稱、路徑引用與 TOML 可解析，並在新對話確認專案技能可見。保留個別專案的設定與擴充，最後更新版本與授權紀錄。
