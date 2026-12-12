---
name: project-review
description: 依專案模板進行五面向程式碼審查，按嚴重度回報具檔案位置的發現。
---

# 審查程式碼

讀取 `../code-review-and-quality/SKILL.md`。以使用者指定的範圍為準；未指定時檢查當前變更（含未暫存及相關新檔），說明審查基準。

審查正確性（規格、邊界、測試）、可讀性、架構、安全與效能。安全及效能問題可分別參照 `../security-and-hardening/SKILL.md` 和 `../performance-optimization/SKILL.md`。依 Critical／Required／Optional／Nit 回報，每項列位置、影響、證據與建議。無發現時列出檢查範圍及缺少的測試。
