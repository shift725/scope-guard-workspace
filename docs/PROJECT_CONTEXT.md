# ScopeGuard 專案脈絡

## 一句話目標

讓接案者把追加需求連回原始約定、估算費用並記錄內部決定；讓面試官能從乾淨環境操作，驗證報價可追溯與帳號隔離。

## 架構與位置

- 規劃、工單、設計與進度位於 `C:\Users\shift\Documents\codex-workspace\scope-guard`。[規劃 repo](https://github.com/shift725/scope-guard-workspace)
- 程式、測試、展示與面試交付文件位於 `C:\Users\shift\Documents\projects\scope-guard`。[產品 repo](https://github.com/shift725/scope-guard)
- 預定以 Django、Django REST Framework、SQLite、Session 與 drf-spectacular 交付。需求及驗收正本為 [MVP 開發工單](<../ScopeGuard — MVP 開發工單.md>)。

## Roadmap

| 階段 | 目標 | 狀態 |
|---|---|---|
| 本機初始化 | 兩個獨立 repo、遠端與工作規範 | 已完成 |
| 核心後端 | 原始基準、評估報價、決策與摘要 | 待實作 |
| 展示與驗收 | 權限與自動化測試、seed、Swagger、文件、實際操作紀錄 | 待實作 |

## 決策紀錄

- 專案至少有一項原始基準。釐清需求記 0 額外分鐘，使欄位只反映新增的工作量。
- 時薪為新台幣整元，上限 NT$1,000,000，單筆工時上限 60,000 分鐘。依當下費率用 Decimal 計價，每筆最後四捨五入到元。
- 採 4 小時預算。Swagger 必須可操作，必要驗收通過且還有 75 分鐘才投入 Vue，以保留回歸時間。

## 目前狀態

- 已完成兩個本機 repo 的初始化，各自指向對應的 GitHub origin。
- 後續分支與提交由使用者操作，Codex 提供驗證結果與建議訊息。
- 產品提案、AI 協作紀錄及必要文件已完成，46 個測試與獨立 Swagger 操作均已通過。工時餘額約 188 分鐘，符合 Vue 投入門檻，接續前端專案清單及同源登入，進度見 [待辦](../tasks/todo.md)。
