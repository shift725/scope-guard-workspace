# ScopeGuard 專案脈絡

## 一句話目標

讓接案者把追加需求連回原始約定、估算費用並記錄內部決定；讓面試官能從乾淨環境操作，驗證報價可追溯與帳號隔離。

## 架構與位置

- 規劃、工單、設計與進度位於 `C:\Users\shift\Documents\codex-workspace\scope-guard`。[規劃 repo](https://github.com/shift725/scope-guard-workspace)
- 程式、測試、展示與面試交付文件位於 `C:\Users\shift\Documents\projects\scope-guard`。[產品 repo](https://github.com/shift725/scope-guard)
- 後端採 Django、Django REST Framework、SQLite、Session 與 drf-spectacular。兩個展示入口為 Vue 與 Swagger。需求及驗收正本為 [MVP 開發工單](<../ScopeGuard — MVP 開發工單.md>)。

## Roadmap

| 階段 | 目標 | 狀態 |
|---|---|---|
| 本機初始化 | 兩個獨立 repo、遠端與工作規範 | 已完成 |
| 核心後端 | 原始基準、評估報價、決策與摘要 | 已完成 |
| 展示與驗收 | 帳號隔離、自動化測試、seed、Swagger、Vue 與交付文件 | 本機驗收通過 |

## 決策紀錄

- 專案至少有一項原始基準。釐清需求記 0 額外分鐘，使欄位只反映新增的工作量。
- 時薪為新台幣整元，上限 NT$1,000,000，單筆工時上限 60,000 分鐘。依當下費率用 Decimal 計價，每筆最後四捨五入到元。
- 採 4 小時預算。Swagger 必須可操作，必要驗收通過且還有 75 分鐘才投入 Vue，以保留回歸時間。

## 目前狀態

- 2026-12-13 已完成 Vue 原始基準新增、編輯與刪除、待決評估編輯與刪除，以及頁首登出。[初版歸檔](../archived/scopeguard-mvp/todo.md) · [擴充規格](../archived/scopeguard-maintenance/SPEC.md)
- 專案至少保留一項基準。已被引用的基準與已決策的評估維持唯讀，待決評估編輯沿用原費率快照。登入依 Session 隔離，Vue 登出結束目前的工作階段。
- Windows、Chrome 與 SQLite 驗收通過。後端 65 項測試通過，OpenAPI 15 個操作且零警告，Vue 建置成功。雙帳號實測已接受摘要為 NT$6,000／240 分鐘，跨帳號讀取回 404，登出後原工作階段讀取回 403。[驗收歸檔](../archived/scopeguard-maintenance/todo.md)
