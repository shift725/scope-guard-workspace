---
name: project-constraints
description: 建立、檢查或收緊專案的品質門檻。在 project-constraints 後接 check、guard 或 ratchet 可選擇操作。
---

# 專案品質門檻

讀取 `../constraint-driven-development/SKILL.md`。在工作標的根目錄讀取或建立 `CONSTRAINTS.md`；AGENTS.md 在另一個規劃資料夾時，明確記載連結位置。

| 用法 | 行為 |
|---|---|
| `$project-constraints` | 盤點技術棧、測試、覆蓋率、lint 與 CI，依現況協議可執行的門檻 |
| `$project-constraints check` | 執行既有檢查並回報結果 |
| `$project-constraints guard` | 檢查差異有無降低門檻、跳過測試、加入抑制或未完成項 |
| `$project-constraints ratchet` | 量測目前值，將議定的改進更新為下限 |

初設時最多釐清四件事：要守住的品質面向、失敗要阻擋或提醒、目標數字、可接受的執行時間。每個門檻記錄理由、指令與耗時，將快速檢查放到編輯循環，昂貴的檢查留給審查或 CI。例外記錄負責人與到期日。依 AGENTS.md 處理新增重要依賴，使用現有技術棧的工具；若未配置檢測工具，標明哪些數字仍待量測。設定後實跑，並把讀取 CONSTRAINTS.md 的位置記入專案指引。
