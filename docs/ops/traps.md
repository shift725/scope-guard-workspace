# 地雷卡（traps）—— 動手前掃一遍，30 秒

> 一行一雷，格式「現象 → 對策（詳:任務名）」；踩到新坑當場加一行，滿 45 行照 maintenance.md §4 精簡。
> 以下為通用種子雷；專案自己的雷隨開發累積在下方。

## 通用（任何專案）
- 動手前先確認「你在哪、要動的東西在哪」——工作目錄與工作標的不一定是同一個地方（見 AGENTS.md〈專案與位置〉）。
- 改制度檔（AGENTS.md／ops／PROJECT_CONTEXT）前先做回溯保護（maintenance.md §2）——有 git 就確認 working tree 乾淨，沒版控就先快照到 `archived/_snapshots/`。
- 「應該可以」「看起來對」不是證據——聲稱要對得上工具輸出，否則標「未驗證」。
- 換模型／新 session 接手半路任務 → 先跑 pacing.md §4 重啟協定：只信檔案，不信上個 session 的記憶；動手前重跑上一個已完成項的驗收。
- **檢查結果全紅或全綠時，先懷疑檢查工具，別急著懷疑產物**——①`git check-ignore` 預設查 index，已追蹤檔一律不回報，`-v` 遇否定規則（`!pattern`）仍回 exit 0；要證明某檔加得進版控，用 `git status --short` 看得到 `??`＋`git add --dry-run <檔>`。②awk／grep 的正規式量詞對多位元組字元是逐位元組處理，`━+`、`。+` 只會匹配最後一個 byte 的重複，含 CJK 或框線字元的比對整批失敗；改用 `index($0, "字面字串")` 或 `grep -F`。③打包後 grep `dist/` 驗前端文案時，帶插值的模板字串在 bundle 裡不是完整句子，正反斷言可能同時恆真；改抓固定前綴的前後文（`grep -oP ".{0,12}固定前綴.{0,60}"`）直接看字面。④跨分支驗收寫成「`git diff <另一分支> -- 檔` 不該再含 X」在合併前恆為假（命中的正是改動本身）；只能驗本分支。⑤`pytest --cov-fail-under=N` 在 coverage 的 `precision` 未設時，差距不到 1 個百分點會被當四捨五入放行，印出 `FAIL … not reached` 卻回 exit 0；設 `[tool.coverage.report] precision = 2`、門檻填實測值本身，判準看 exit code。⑥刪掉有覆蓋的死碼會讓覆蓋率百分比下降（分子分母同減）；百分比閘門要配「未覆蓋行數不得增加」一起看，別因為紅了就把刪碼改回去。⑦反向驗證（暫時弄壞一處 → 確認閘門轉紅 → 還原）不可用 `git checkout -- <檔>` 還原：該檔若另有未 commit 的改動會被一起回滾，閘門照樣轉綠；一律用事前 `cp` 的備份＋md5 複驗。⑧驗收 grep 寫成單行字面字串時，formatter（prettier、ruff 等）可能把那段程式折成多行，計數恆為 0；改用去掉空白與換行後比對（`tr -d ' \n' < f | grep -oF '…'`）或多行比對（`rg -U`、`grep -Pzo`），盤點 caller 也一樣。
- **rebase 的四個雷**——①HEAD 已在目標分支之上時，目標分支新增的設定檔是被追蹤檔，別沿用「複製進來、用完刪掉」的習慣：刪了 `rebase --continue` 靜默不前進（`git status` 才看得到 ` D`）。②「兩邊都留」解衝突時看 hunk 邊界：hunk 從物件／dict 內部開始時，兩塊之間要補分隔符，漏了會黏成一個物件、肉眼看不到——lint 要當 `--continue` 的閘門，不是事後跑。③跨過大型格式化 commit 的 rebase 別硬解：先用 `commit-tree` 把來源分支每顆的樹以同版 formatter 重寫，再 `rebase --onto`。④rebase 沒有衝突不等於能跑：來源分支的獨有檔依賴主幹刪掉的函式／欄位時，git 不報衝突，lint／build 照樣綠、執行期才壞；動手前對主幹刪掉的每個名稱 `git grep <名稱> <來源分支>` 盤點斷點。
- **提議把同一檔的改動拆進多顆 commit（`git add -p`）時，中間那顆會壞得靜悄悄**——新增的 import 與使用它的程式碼分屬不同 hunk，被分進前一顆就成了未使用的 import：單獨 lint 會紅、測試照樣綠，最終版本又是乾淨的，只有 bisect 或單獨 revert 時才現形。提議分段時附上逐顆驗證（`git show <commit>:<檔>` 餵給 linter 的 stdin 模式），或讓同一個檔整檔歸同一顆。
- **改函式簽名前 grep 要看「呼叫」而非「import」**——只 import、從未呼叫的模組會讓 caller 數量被高估，拆解時算錯影響面。
- **含金鑰／帳密的檔，內容一律只計數或遮蔽後輸出**——讀檔工具、編輯工具的比對文字、`cat`、未遮蔽的 `grep`／`sed -n`、裸 `git diff`（刪除行也算）都會把內容印進對話紀錄；查這類檔用 `grep -c` 或遮蔽後再印。
- **往共用 config dict 加一列前，先 grep 它的「精確集合」斷言**——同一份 config 常被兩層測試守著：一層寫子集（加東西不會紅）、一層寫精確集合（加東西必紅）；只 grep 功能關鍵字可能兩層都不命中，只跑改動檔的測試會漏掉另一層。
- **CI 大量等待逾時、而且逾時的是沒動到的測試時，先懷疑機器慢**——比一下單元測試的耗時：連單元測試都慢 1.5～2 倍就是 runner 慢，只重跑失敗的 job（`gh run rerun <id> --failed`），不要改測試或調大逾時。

## 本機環境（依當前機器的作業系統對號入座；標 [Windows] 的在 Linux／macOS 上略過）
- **[Windows] 工具鏈會無聲改寫換行符，CR 也會讓檢查失準**——①Git Bash 的 `sed -i` 把整檔 CRLF 吃成 LF，改 CRLF 檔改用 `perl -i -pe`；②Python 的 `write_text()`／`open(w)` 在 Windows 上把 LF 寫成 CRLF，要保原樣用 `open(..., newline='')`；症狀是 git diff 整檔變動、或一批只有 stat 差異的假 `M`（`git diff --numstat` 看得出真假），`.gitattributes` 的 `eol=lf` 救得了 repo、救不了工作區。③改 CRLF 檔時 perl 的 `$` 錨點卡在 `\r` 之前，`s/…;$/…/` 靜默不匹配；拿掉 `$` 或寫 `\r?$`。④Git Bash 的 `grep -c $'\r'` 恆匹配每一行（數字剛好等於總行數，像正確答案）；MSYS2 的 `sed` 讀檔就剝掉 CR，`sed -n 'Np' f | cat -A` 會謊報成 LF。數 CR 用 `tr -cd '\r' < f | wc -c` 或 `file`。
- **[Windows] PowerShell 5.1**——沒有 `&&`；`Invoke-RestMethod` 送中文 JSON 要先自轉 UTF-8 bytes，否則中文變 `?`；`Get-Content` 對 LF-only 檔的行數統計不可靠（實測 28 行檔回報 7），數行數用 可顯示行號的讀檔工具或數 LF byte。

## 本專案（隨開發累積）
- [Windows] 關閉 venv 啟動程序後，Django 子程序仍可能監聽 → 驗收用 `runserver 127.0.0.1:0 --noreload`，從啟動訊息取得埠號，結束時關閉本次啟動的程序樹，再核對該埠監聽數為 0。
- [Windows] `with sqlite3.connect(...)` 結束交易後仍持有資料庫檔案 → 以 `contextlib.closing` 或明確呼叫 `close()` 釋放驗收讀取連線，再清除專用暫存資料庫。
- [Windows] 關閉 `npm run dev` 啟動程序後，Vite 子程序有時仍監聽 → 記錄驗收埠，關閉後複查監聽數。需要補清時先比對 PID、建立時間與命令參數，再只結束該次的驗收程序。
- Vite 的 Node.js 版本門檻可能低於鎖定的建置相依 → 以 lockfile 的 `engines.node` 交集撰寫啟動需求，另列實跑版號。
- 同一產品已有 Vite 預覽時，CLI 的 `vite:command-lock` 會拒絕啟動第二個預覽 → 用 `vite.preview()` 在獨立埠啟動測試預覽，清理該次程序與資料。[驗收紀錄](../../archived/scopeguard-maintenance/todo.md)
