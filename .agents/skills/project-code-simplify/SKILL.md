---
name: project-code-simplify
description: 簡化近期或指定範圍內的程式碼，同時保持既有行為。
---

# 簡化程式碼

讀取 `../code-simplification/SKILL.md`、AGENTS.md 與工作標的的既有慣例。辨識變更、呼叫端、邊界條件與現有測試，先建立基準。逐項消除有礙閱讀的巢狀結構、重複邏輯、含糊名稱或已確認的死碼。每次改動後跑相關測試；行為有異時撤回自己該步的修改。完成後執行測試與建置，檢查差異，必要時使用 `$project-review`。
