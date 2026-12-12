---
name: project-build
description: 依已核可的專案計畫實作並驗證下一個任務。project-build auto 或 all 接續整份計畫，遵守專案節奏與 Git 分工。
---

# 依計畫實作

讀取 `../incremental-implementation/SKILL.md`、`../test-driven-development/SKILL.md` 與 `docs/ops/pacing.md`。先辨識規劃根目錄與工作標的，驗證與 Git 指令在工作標的執行。

1. 預設只做下一個未完成項；技能名稱後的 `auto` 或 `all` 表示按相依順序接續。先讀取已核可的規格、計畫與 todo。若缺規格，先走 `$project-spec`；若缺計畫，在互動工作走 `$project-plan` 並取得核可；無人值守時依 AGENTS.md 記錄缺項。
2. 有 Git 時比對 `git status --short` 與已記錄的起始狀態（T0）。保留既有修改；若與本任務衝突，先釐清。恢復半途工作先重跑上一已完成項的驗證。
3. 讀取本項驗收與程式慣例。對行為變更先寫失敗測試，再做最小實作；執行本項驗證、適用的回歸測試及建置。文件任務則用規格指定的文件驗收。
4. 記錄實際輸出，勾選通過的項目並更新「位置」。依 AGENTS.md 的 Git 分工收口：由 Codex 提交時只納入本項檔案；由使用者提交時保留變更並於整體收尾附訊息；無 Git 時以工作檔記錄。最後一筆提交在更新進度及歸檔之後。
5. 單項模式於本項結束後回報。`auto`／`all` 依 AGENTS.md〈工作節奏〉的 GPT 型號表執行。互動工作中，S 在 checkpoint 回報並等待確認；F 記錄驗收與進度後接續已核可的計畫。使用者指定停點、遇不可逆操作、規格矛盾或超出授權時，保存位置並依 judgment.md §3 處理。
6. 驗收失敗時讀取 `../debugging-and-error-recovery/SKILL.md`，保留失敗輸出；達重試上限時換方法。全部完成後依 judgment.md §2 檢查與歸檔，回報通過項、待人工驗收項及適用的提交資訊。
