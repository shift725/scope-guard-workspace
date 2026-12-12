# 執行節奏與中斷續作

> 開場依 AGENTS.md〈工作節奏〉的 GPT 型號表選 F 或 S，再依 §5 執行。兩者都保留規格、計畫、驗收證據與續作位置。無子代理時由主對話分段執行。
> 讀取專案內建的 $project-spec、$project-plan、$project-build 技能取得格式與步驟。附錄 A 的填空在實作任務時使用。

## 1. 開工前：`$project-spec` 產 SPEC.md（規格不全，不准動 plan）

- 用 **`$project-spec`**：跟使用者釐清後，產生 SPEC.md 到專案根目錄（Objective／Tech Stack／Commands／Project Structure／Code Style／Testing Strategy／Boundaries／Success Criteria／Open Questions）。
- 大需求拆模組時（`$project-spec` 的 Phase 0），SPEC.md 換成根目錄的 capability map＋各模組的 `SPEC-<module>.md`；本制度提到 SPEC.md 的地方都指這一組檔案。
- 若環境未列出技能，直接開啟本資料夾的 .agents/skills/project-spec/SKILL.md；技能檔也無法取得時，採附錄 A。
- 不論誰產的，SPEC 過三個不變式才算立好（缺哪項就用 judgment.md §3 問法一次問齊）：
  1. **Success Criteria 機器可判**（測試指令＋預期、grep pattern、檔案存在性…）；「品質好」「做完整」不算。
  2. **Boundaries 三層俱全**：always do／ask first／never do——禁區與預算上限寫明。
  3. **Objective 含動機**（為什麼做）——規格沒寫到的邊角取捨靠它。
- 先把規格寫清楚，未決事項明列於 Open Questions。

## 2. 拆解：`$project-plan` 產 tasks/plan.md＋tasks/todo.md

- 用 **`$project-plan`**：讀 SPEC 後產 `tasks/plan.md`（Overview／Architecture Decisions／分 phase 任務清單＋checkpoint／Risks／Open Questions）與 `tasks/todo.md`（任務清單，每任務含 Acceptance／Verification／Dependencies／Files／尺寸）。格式照 planning-and-task-breakdown skill 的範本走。
- 不論誰拆的，每個任務過四個不變式（標準模式逐項檢查）：
  1. 有 **Acceptance criteria＋Verification**（跑什麼指令、看什麼結果）；寫不出＝需求還沒懂，回 §1。
  2. 尺寸 **≤5 檔**（skill 的 S/M 級）；「一個專注 session 做不完」「標題出現『和』」＝該拆。
  3. 依依賴排序；真正獨立可並行的標註出來（考慮派工，dispatch.md §1）。
  4. 每 2–3 個任務有一個 checkpoint（skill 範本內建；沒有就補）。
- 任務的 Files 要把「被刪除項的 caller」一起列進去：拆解時對要刪的東西 grep caller，放進同一任務（2026-09-02 實證：刪掉一個函式時，另一個模組的 import 當場斷，只好把後面任務的一段提前做）。
- todo.md 檔頭補一行「位置」欄（skill 範本沒有，這是本制度的斷點續作欄）：
  `> 位置：{現在做到哪、下一步一句}——每次 checkpoint 更新`
- 任務做完時，連同底下的驗收與驗證子項一起打勾（skill 範本的子項也是核取方塊）——重啟協定看到任何沒勾的方塊，都會當成任務還在半路。

## 3. 執行循環（每個任務跑一輪：做 → 驗 → 記）

- 用 **`$project-build auto`** 逐任務執行（每個任務跑適用的 TDD、測試與建置，記錄結果後按專案 Git 規則收口）；標準模式每到 plan 的 checkpoint 就停下回報、等使用者說繼續，這條優先於 `$project-build auto` 的「核可後一路跑」（見 §5）。指令不可用就手動照「做 → 驗 → 記」。工作標的在外部 repo 時，git 與測試在那個 repo 跑，SPEC 與 `tasks/` 留在本資料夾。
- `$project-build auto` 開工前的乾淨基準檢查以 T0 記錄的既有狀態為準：首次執行時將已存在的變更記成 T0；工作標的 repo 平常就有未追蹤檔時，記進 T0，別當成髒工作區停下來（2026-10-05）。
- 每項任務都要執行驗證並記錄結果。S 在每項結束時、F 在每個 checkpoint，用以下三問複核；已知驗收失敗時先處理再往下：
  1. Verification 的輸出真的貼出來了？（「應該會過」不算——judgment.md §2）
  2. 動到的檔案都在 SPEC Boundaries／任務 Files 範圍內？（超出 → 先停下回報，不要先斬後奏）
  3. todo.md 勾了、結果一行記了、「位置」行還準？（沒更新＝下個 session 會迷路）

## 4. checkpoint 與重啟協定

**checkpoint**（到 plan 內建 checkpoint、或連續工作約 45 分鐘、或感覺 context 變長吃力——先到先觸發）：
- 跑該 checkpoint 的檢查清單（測試全綠、build 乾淨、關鍵流程通）。
- 更新 todo.md「位置」行：現在做到哪＋下一步一句。
- 中間結論／長輸出落檔進 `tasks/`，別只留在對話裡。

**重啟協定**（新 session／換模型接手／context 被壓縮後，看到 todo.md 有未完成任務就跑）：
1. 依序讀：SPEC.md → tasks/plan.md → tasks/todo.md → traps.md（≤5 分鐘）。
2. 找第一個未完成任務。有上一個已完成項目時，動手前先重跑它的 Verification；若第一項尚未開始，先確認基準狀態。
3. 不一致（檔案變了、測試紅了）→ 先修 todo 並回報，不要帶著錯誤地圖前進。
4. 只信檔案，不信「上一個模型應該做完了」。

## 5. 模式差異（模式判定見 AGENTS.md〈工作節奏〉）

| 項目 | S（標準模式） | F（里程碑模式） |
|---|---|---|
| 任務尺寸 | ≤5 檔（S/M 級），超過必拆 | 可整併成里程碑級大項 |
| 自檢三問 | 每個任務 | 每個 checkpoint |
| plan／todo | `$project-plan` 產出後逐項照走；要動結構先問 | 可自行增刪任務、調粒度；todo 仍必須存在 |
| 執行 | `$project-build auto` 在互動工作的每個 checkpoint 回報、等確認 | `$project-build auto` 在 checkpoint 記錄驗證並接續，直到已核可的計畫結束或抵達指定停點 |
| todo「位置」行＋重啟協定 | 必須 | 必須（斷點續作對誰都是硬需求） |

只要求下一項（`$project-build`）時，兩種模式都在該項結束後回報。換模型接手時依 §4 恢復進度，再用新主模型重新查表。對已核可的無人值守工作，在 checkpoint 記錄證據與位置；若核可範圍到此為止或遇重大決策，留下阻礙並結束本輪。

## 6. 護欄

- 同一任務連 2 次 Verification 不過 → 停，走 judgment.md §4 換路程序（禁止原樣第三試）。
- todo 全部完成 ≠ 完成——回 judgment.md §2 跑完整 DoD 才准報完成。
- 單一任務拆出 >15 個任務 → 太大，先跟使用者拆成里程碑。
- 發現 todo 與現實不符（檔案已被改、規格已變）→ 先修 todo 再動手；規格變了連 SPEC 一起更新（spec 是活文件，spec-driven-development skill 同款規則）。

## 附錄 A：最小備援格式（僅 `$project-spec`／`$project-plan` 及其本地技能檔皆無法取得時用）

`SPEC.md` 三節：**目標**（做什麼＋為什麼）／**驗收**（機器可判清單）／**範圍與禁區**（含預算上限）。

`tasks/plan.md`：

```text
# plan — {任務名}（{YYYY-MM-DD}）
## 路線（3–7 步，每步一句）
{…}
## 風險與前置
{已知雷（引 traps.md 對應行）／要先確認的事／依賴順序}
```

`tasks/todo.md`：

```text
# todo — {任務名}
> 位置：{現在做到哪、下一步一句}
- [ ] T1 {一句動作}｜驗收：{機器可判}｜檔數：≤{N}
- [ ] T2 {…}｜驗收：{…}｜檔數：{…}
```
