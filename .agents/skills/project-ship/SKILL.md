---
name: project-ship
description: 執行上線前的品質、安全與測試審查，產出 GO／NO-GO、阻擋項與回滾計畫。
---

# 上線前驗收

讀取 `../shipping-and-launch/SKILL.md`、`docs/ops/judgment.md` §2 與 `docs/ops/dispatch.md`。先明確界定發布候選版本、變更範圍與驗收標的。

1. 同一份差異分別依 `.codex/agents/code-reviewer.toml`、`.codex/agents/security-auditor.toml`、`.codex/agents/test-engineer.toml` 檢查品質、安全與測試覆蓋。可派工時讓三位角色平行做只讀審查；若變更至多兩檔、少於 50 行，且未涉及授權、付款、資料存取或環境設定，可直接在主對話完成。無法派工時，主對話依三份角色說明逐一審查，回報實際方式；高風險變更依 dispatch.md §5 取得獨立意見。
2. 合併重複發現，補查適用的效能指標、鍵盤操作與可及性、環境設定、遷移、監控、文件及變更紀錄。列出實跑的測試結果與尚待驗收的項目。
3. 回報 **GO 或 NO-GO**、阻擋項（附位置與影響）、建議修正、剩餘風險、三份審查摘要。Critical／High 安全問題列為阻擋項；風險接受由使用者決定。
4. 給出回滾的觸發條件、負責人或角色、步驟與復原驗證；未有依據的復原時間標示為待確認。GO 須有可執行的回滾計畫。輸出上線建議後結束此流程，實際發布依使用者授權另行執行。
