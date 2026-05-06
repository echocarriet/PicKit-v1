# AGENTS.md

## 專案概述
PicKit-v1 — `Vue 3 + Vite 8 + Tailwind CSS v4 + PWA (Workbox)` 的前端單頁應用，主功能為客戶端本地圖片裁切、圓角處理、格式輸出（JPEG/PNG）、下載與分享。

## 常用指令
- `npm install`：安裝依賴
- `npm run dev`：啟動開發伺服器
- `npm run build`：產生正式版輸出至 `dist/`
- `npm run preview`：本機預覽 `dist/`
- `npm run lint`：執行 `oxlint` + `eslint`
- `npm run format`：用 Prettier 格式化 `src/`

## 關鍵規則
- 本專案目前是純前端架構，所有圖片處理在瀏覽器端完成，禁止在未明確需求下新增伺服器依賴。
- `HomeView.vue` 同時承擔 UI 與核心影像邏輯；新功能若會擴大狀態複雜度，需先拆分 composable 或子元件再擴充。
- PWA 設定以 `vite.config.js` 的 `VitePWA` 區塊為單一真實來源，不可只改 `public/manifest.webmanifest` 而不同步 plugin 設定。
- 輸出格式與圓角互動有隱性規則（圓角 > 0 會建議/切換 PNG）；修改壓縮流程時必須維持此一致性或同步更新文件。
- 功能開發使用 `docs/plans/` 記錄計畫；完成後移至 `docs/plans/archive/`。

## 詳細文件
- ./docs/README.md — 項目介紹與快速開始
- ./docs/ARCHITECTURE.md — 架構、目錄結構、資料流
- ./docs/DEVELOPMENT.md — 開發規範、命名規則
- ./docs/FEATURES.md — 功能列表與完成狀態
- ./docs/TESTING.md — 測試規範與指南
- ./docs/CHANGELOG.md — 更新日誌
