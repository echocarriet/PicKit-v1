# CHANGELOG.md
## 2026-05-06
- 專案命名全面統一為 `PicKit-v1`：同步更新 `package.json`/`package-lock.json` 的工程識別名稱。
- 同步更新使用者可見名稱：`index.html`、`vite.config.js` PWA manifest、`public/manifest.webmanifest`、`public/offline.html`。
- 同步更新文件品牌名稱：`README.md`、`docs/README.md`、`AGENTS.md`。


## 2026-05-06
- 建立文件體系：`AGENTS.md`、`docs/README.md`、`docs/ARCHITECTURE.md`、`docs/DEVELOPMENT.md`、`docs/FEATURES.md`、`docs/TESTING.md`、`docs/CHANGELOG.md`。
- 補齊專案現況文件化：前端純客戶端影像處理、PWA 更新與離線流程、無後端/無 DB/無認證邊界。
- 定義計畫文件流程：`docs/plans/` 開發中計畫、`docs/plans/archive/` 完成歸檔。

## 既有程式（本次文件整理時觀察）
- 使用 Vue 3 + Vite 8 + Tailwind v4。
- 主功能集中在 `src/views/HomeView.vue`：上傳、裁切、圓角、壓縮、下載、分享。
- PWA 設定於 `vite.config.js` 並於 `App.vue` 顯示 SW 更新提示。
