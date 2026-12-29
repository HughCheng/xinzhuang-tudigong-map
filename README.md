# 新莊土地公廟地圖

手機優先、戶外高對比的新莊區土地公廟田野尋訪地圖。

- **公開唯讀**：地圖（官方立案／待尋訪／座標待確認／無座標誠實標示）、清單搜尋篩選、即時 GPS 定位最近 5 間、Google Maps 導航。
- **管理模式（Google 登入驗證本人帳號）**：原地解鎖編輯 `visited`、`visited_date`、`notes`、補登 GPS 座標、現場拍照上傳至私人 Google Drive（預設登入才看得到照片）、一鍵新增巷口小祠。

## 檔案結構

- `index.html`：GitHub Pages 單頁網站前端（填入 `APP_CONFIG` 後上線）
- `manifest.json`、`icon.svg`：手機「加入主畫面」PWA 設定與圖示
- `Code.gs`、`appsscript.json`：Google Apps Script 後端 API（設定放在「指令碼屬性」，不寫死任何 Gmail 或金鑰）
- `temples_import.csv` / `temples_import.json`：整理後的 48 間廟宇匯入資料（含 `id`、`photo_ids`、`updated_at`，且「福泰宮」已依備註改回 `pending`）

> 若你要把這個 repo 設為 **Public（公開）**，請注意 `index.html` 內本來就不含 Gmail 或私密金鑰；但 **建議不要將 `temples_import.csv` 之外的私人筆記或憑證放進 repo**。
