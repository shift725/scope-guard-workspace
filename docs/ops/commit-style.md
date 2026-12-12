# commit 訊息風格

> AGENTS.md 鐵則的兩個 git 條件行都指向本檔：agent 自己 commit 時照寫；使用者 commit 時照本檔草擬訊息交給他。不用 git 的專案用不到本檔。

## 格式

- 標題：`<type>(<scope>): <subject>`（Angular 風格）。type 與 scope 用英文，subject 與 body 用繁體中文。
- 標題一行 ≤72 欄（中文字算 2 欄），結尾不加句點；subject 若用英文，寫祈使句、開頭小寫。
- body 與標題之間空一行，寫「為什麼改、改了什麼」，不寫「怎麼改」；約 72 欄換行。影響面、副作用、刻意不做的範圍寫在 body 結尾或 footer。
- footer：破壞性變更寫 `BREAKING CHANGE: <說明>`；引用 issue 寫 `Closes #123`／`Refs #123`。
- 不加 `Co-Authored-By` 尾註。

## type 怎麼選

- 常用：`feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`build`、`ci`、`chore`、`revert`。
- `style` 只指程式碼格式（空白、縮排、分號），不是 UI 的視覺樣式；UI 視覺修改沒有新功能歸 `refactor`，加了新元件或新行為歸 `feat`。
- 修 bug 一律 `fix`，順手修的也一樣，不要藏在 `refactor` 裡。
- scope 用模組或目錄名（如 `views`、`api`、`auth`），能加就加。

## 拆分

- 可以各自獨立 revert 的改動拆成多顆 commit；緊密耦合的改動放同一顆。
