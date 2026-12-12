---
name: project-webperf
description: 檢查 Web 頁面的載入、渲染與 Core Web Vitals。可依原始碼初查或根據實際量測深入分析。
---

# 網頁效能審查

確認標的是有瀏覽器介面的頁面。讀取 `.codex/agents/web-performance-auditor.toml` 內的角色說明與 `../performance-optimization/SKILL.md`。依 dispatch.md 可使用角色子代理時，提供同一組輸入；否則在本對話依角色說明審查。

- **Quick**：只有原始碼時，列出檔案位置、潛在影響與建議，量測欄標為未量測。
- **Deep**：分析使用者提供的 Lighthouse、PageSpeed、CrUX、DevTools trace，或用已配置的工具量測指定網址。每個數字附資料來源、頁面與條件，區分真實使用者及實驗室資料。

回報分數表、依影響排序的發現、現有優點與可驗證的改善。已有報告時可直接使用，不需另行安裝瀏覽器工具。
