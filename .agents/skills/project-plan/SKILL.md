---
name: project-plan
description: 將已確認的規格拆成可驗收任務，建立或續寫 tasks/plan.md 和 tasks/todo.md。
---

# 拆解計畫

讀取 `../planning-and-task-breakdown/SKILL.md`、`docs/ops/pacing.md` §2 及已核可的規格。先只讀現有程式，查清相依與目前進度；規劃階段只寫工作文件。若用戶端處於禁止寫檔的 Plan mode，先展示計畫，回到可寫模式後再保存。

1. 確認目標模組及要改的檔案。若現有計畫含其他工作未勾項，先確認處置方式。
2. 垂直拆出可獨立驗收的小步，每項列出相依、檔案、驗收條件與驗證指令。預設每項至多五檔，每二至三項安排 checkpoint。
3. 在規劃根目錄寫入 `tasks/plan.md` 與 `tasks/todo.md`。todo 檔頭加「位置」一行，記錄目前步驟與下一步。
4. 提交計畫供使用者確認，取得核可後再進入實作。
