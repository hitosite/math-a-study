# 向前一步｜數學 A：GitHub Pages 部署包

本包已編譯完成，無須安裝 Node.js，也無須執行 npm 或 GitHub Actions。
網站含三章十節、72 道原創基礎示範、提示、錯題本、複習與本機備份。
章節依「4008」目錄編排；非課本原題，尚未經學校或老師審核。

## 1. 解壓縮

解壓縮 ZIP，應直接看到：

- `index.html`
- `assets/` 資料夾（內有 JS 與 CSS）
- `manifest.webmanifest`
- `.nojekyll`（部分電腦預設隱藏此檔）
- `README.md`

不要把 ZIP 檔本身上傳，也不要多包一層資料夾。
GitHub 儲存庫根目錄必須直接看得到 `index.html`。

## 2. 建立公開儲存庫並上傳

1. 登入自己的 GitHub，按右上角「＋」→「New repository」。
2. 建議名稱 `math-a-study`。設為 **Public**，不要放入任何私人教材、學生姓名或學習備份。
3. 建立後，按「uploading an existing file」；若已有檔案，按「Add file → Upload files」。
4. 把解壓縮後的所有檔案與 `assets` 資料夾拖入網頁。
5. 確認 `assets` 資料夾有被上傳。若系統無法選隱藏檔，可在 GitHub 用「Add file → Create new file」建立 `.nojekyll`（內容留一空行即可）。
6. 按「Commit changes」完成上傳。不要上傳父層資料夾。

GitHub Free 支援公開儲存庫的 Pages；仍受 GitHub 當時的使用條款與限制約束。
本包不包含任何需付費 API，也不要求購買網域。

## 3. 開啟 Pages

1. 進入儲存庫「Settings」。
2. 左側「Pages」。
3. 「Build and deployment」的 Source 選 **Deploy from a branch**。
4. Branch 選你剛上傳的分支（通常是 **main**）。
5. Folder 選 **/ (root)**，按 **Save**。
6. 等待 GitHub 完成部署；以 Pages 畫面顯示的實際網址為準。

若帳號為 `你的帳號`、儲存庫為 `math-a-study`，常見網址格式為：

`https://你的帳號.github.io/math-a-study/`

此格式只是示例，不代表網站已上線。成功網址須從 GitHub Pages 頁面取得。
若一時未出現，查看儲存庫「Actions」裡的 Pages 部署是否成功。

## 4. 上線後驗收

- 首頁看得到「3 章、10 節、72 道原創示範題」。
- 「課程」可開啟三章十節，各節可開始三題。
- 進入課程頁後重新整理，頁面仍可開啟。
- 題目提示按 1→2→3 順序展開，答案需主動查看。
- 保存一題後，到錯題本或「複習 → 全部安排」能看到紀錄。
- 關閉後用同一瀏覽器、同一網址重開，紀錄仍在。
- 「設定」可匯出備份；要還原時先選擇檔案，確認後才替換。
- 用手機 Safari/Chrome 獨立分頁測試；可用瀏覽器「加入主畫面」，不保證離線使用。

此版採用 Hash 路由，網址會像 `/#/course`，這是正常設計，可避免 GitHub Pages 刷新時 404。

## 5. 學習紀錄與隱私

紀錄只保存在目前瀏覽器的 localStorage，不會上傳至 GitHub，不需要學生帳號。
移到 GitHub Pages 後，Skywork 預覽網址的舊紀錄不會自動搬過來：

1. 在原本 App「設定」匯出 JSON。
2. 在新的 GitHub Pages App「設定」選擇 JSON 備份。
3. 核對後按「確認替換並還原」。

請固定使用同一個帳號網域與儲存庫網址，並定期匯出。
GitHub 同一個 `username.github.io` 網域下的其他網站可能共享瀏覽器儲存範圍；不要在同一網域架設不信任的程式，也避免部署多份共用此 App 儲存鍵的副本。
清除網站資料、改用其他瀏覽器/裝置或無痕模式，可能無法保留紀錄。
不要把 JSON 學習備份提交到公開儲存庫。

## 6. 更新網站

這是可直接發布的「編譯後網站檔」，不是完整可編輯原始碼。
未來更新時，保留網址與儲存庫，將新部署包的網站檔上傳替換，完成後等 GitHub 再部署。
更新前先匯出學習紀錄備份。

## 尚未自動完成

此部署包不會代替你登入 GitHub、建立儲存庫或開啟 Pages。
請完成以上步驟後，再以 GitHub 顯示的實際網址驗收。

GitHub 官方參考：https://docs.github.com/en/pages/quickstart
