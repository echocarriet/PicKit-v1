# ARCHITECTURE.md

## 架構總覽
- 型態：前端單頁應用（SPA）
- 執行環境：瀏覽器（圖片處理在 Canvas）
- 打包器：Vite
- PWA：`vite-plugin-pwa`（Workbox）
- 資料持久化：目前無（不寫入後端、不寫入本地 DB）

## 目錄結構與檔案用途
| 路徑 | 用途 | 關鍵性 |
| --- | --- | --- |
| `src/main.js` | Vue 入口；掛載 Pinia、Router | 啟動鏈核心 |
| `src/App.vue` | 全域殼層、`RouterView`、PWA 更新/離線提示 | 全域 UX 與 SW 提示核心 |
| `src/router/index.js` | 路由註冊（目前僅 `/`） | 導頁唯一入口 |
| `src/views/HomeView.vue` | 圖片功能主頁，包含裁切、壓縮、下載、分享邏輯 | 業務核心 |
| `src/views/AboutView.vue` | 預設模板頁，未被路由使用 | 可清理候選 |
| `src/stores/counter.js` | 預設 Pinia store，未被功能使用 | 可清理或擴充 |
| `src/assets/main.css` | Tailwind 匯入與基礎樣式 | 样式入口 |
| `src/assets/base.css` | 早期模板樣式變數（含深色模式） | 與 Tailwind 並存，需防衝突 |
| `public/offline.html` | 離線導覽 fallback 頁 | PWA 離線體驗 |
| `public/manifest.webmanifest` | 靜態 manifest（已與 plugin manifest 重複） | 需與 `vite.config.js` 保持一致 |
| `vite.config.js` | 插件、alias、PWA 行為 | 建置/PWA 單一配置源 |
| `index.html` | HTML 模板，掛載 `#app`、manifest/meta | 首頁骨架 |

## 啟動流程
1. 瀏覽器載入 `index.html`，建立 `#app` 根節點。
2. `src/main.js` 執行 `createApp(App)`。
3. `main.js` 注入 Pinia 與 Router。
4. `App.vue` 載入 `RouterView`，渲染 `HomeView.vue`。
5. `App.vue` 同步註冊 `useRegisterSW({ immediate: true })`，監聽：
- `needRefresh`：有新版 Service Worker
- `offlineReady`：離線資源已可使用
6. `HomeView.vue` 等待使用者選圖，觸發 `createImageBitmap` 與壓縮流程。

## 資料流（圖片處理）
1. 使用者透過 `<input type=file>` 選圖。
2. `onPickFile()` 建立 `imageFile`、`imageBitmap`，重設狀態並首次 `compressImage()`。
3. `compressImage()` 依 `ratio`、`cropOffsetX/Y` 計算裁切區，建立 Canvas。
4. 若圓角 > 0 套用 clip path；否則 JPEG 會先鋪白底避免透明黑底。
5. `canvas.toBlob(type, quality)` 生成輸出，更新 `processedBlob` 與 `previewUrl`。
6. `saveToDevice()` 嘗試 `showSaveFilePicker`，不可用時退回 `<a download>`。
7. `shareImage()` 嘗試 `navigator.share + canShare(files)`，失敗則退回下載。

## API 路由總覽表
本專案目前沒有後端 API；以下表格保留未來擴充格式。

| Prefix | 檔案 | 認證 | 說明 |
| --- | --- | --- | --- |
| N/A | N/A | N/A | 目前為純前端專案 |

## 統一回應格式範例
目前沒有 HTTP API 回應格式。若未來新增，建議採：
```json
{
  "success": true,
  "data": {},
  "error": null,
  "meta": {
    "requestId": "uuid",
    "timestamp": "2026-05-06T00:00:00.000Z"
  }
}
```

## 認證與授權機制
- 現況：無帳號系統、無 JWT、無 middleware。
- 影響：所有功能可匿名使用，資料不離開裝置。
- 若導入會員/雲端功能，需至少定義：
- token 儲存策略（memory/session/localStorage）
- refresh token 失效策略
- 路由守衛（frontend）與 API middleware（backend）

## JWT 參數與有效期
- 現況：未使用 JWT。
- 建議（未來）：Access Token 15-30 分鐘；Refresh Token 7-30 天；所有敏感操作需後端二次驗證。

## 資料庫 Schema
- 現況：無資料庫、無 ORM、無 migration。
- 若未來新增任一資料表，需在本文件新增：欄位、型別、Nullable、預設值、索引、唯一鍵、外鍵關係。

## 金流 / 第三方整合流程
- 現況：無金流，無雲端儲存第三方 SDK。
- 已使用瀏覽器原生 API：
- `createImageBitmap`
- `CanvasRenderingContext2D`
- `showSaveFilePicker`（可選）
- `navigator.share`（可選）
- 流程特性：所有第三方依賴都在瀏覽器能力層，不涉及伺服器 webhook 或交易狀態同步。
