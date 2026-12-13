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

- ScopeGuard MVP 已完成本機實作與驗收。Vue 和 Swagger 均可用一般帳號操作從建立原始基準到決策摘要的完整流程。
- 應保留原始基準的唯讀性、報價費率快照、不可反轉的決策及 Session 帳號隔離。已驗證環境為本機 Windows、Chrome 與 SQLite。
- 46 個後端測試通過，OpenAPI 驗證零警告，Vue 建置成功。雙帳號實測摘要 NT$4,500／180 分鐘，決策衝突回 409，跨帳號讀寫回 404。[驗收與規劃歸檔](../archived/scopeguard-mvp/todo.md)
