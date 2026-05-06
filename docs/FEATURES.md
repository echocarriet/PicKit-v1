# FEATURES.md

## 功能狀態總覽
| 功能 | 狀態 | 核心檔案 |
| --- | --- | --- |
| 圖片上傳與讀取 | 已完成 | `src/views/HomeView.vue` |
| 裁切比例切換 | 已完成 | `src/views/HomeView.vue` |
| 預覽拖曳裁切定位 | 已完成 | `src/views/HomeView.vue` |
| 圓角處理 | 已完成 | `src/views/HomeView.vue` |
| JPEG/PNG 輸出 | 已完成 | `src/views/HomeView.vue` |
| 下載到裝置 | 已完成 | `src/views/HomeView.vue` |
| Web Share 分享 | 已完成（裝置支援時） | `src/views/HomeView.vue` |
| PWA 離線提示與更新提示 | 已完成 | `src/App.vue`, `vite.config.js` |

## 功能行為明細

### 1. 圖片上傳與初始化
- 入口：`onPickFile(event)`。
- 輸入來源：`<input type="file" accept="image/*">`。
- 必要條件：必須選到第一個檔案（`files?.[0]`）。
- 行為：
- 清空前一次壓縮結果與預覽 URL。
- 建立 `imageBitmap` 供後續 Canvas 繪製。
- 重置圓角為 `0`、輸出格式為 `image/jpeg`、裁切偏移為 `0`。
- 自動觸發首次壓縮。
- 錯誤情境：`createImageBitmap` 失敗時顯示 `讀取圖片失敗，請換一張再試。`。

### 2. 裁切比例與拖曳定位
- 比例選項：`original`, `9:16`, `3:4`, `4:5`, `1:1`。
- 預設值：`original`。
- 非標準機制：
- 當比例非 `original` 時，使用者可在預覽圖 `pointer` 拖曳。
- `cropOffsetX/Y` 範圍固定 `[-1, 1]`，避免超界。
- 業務邏輯：
- `getCropRect()` 先算來源與目標比例差，再決定以寬裁切或高裁切。
- 拖曳只改偏移，不改目標比例。
- 常見誤區：把拖曳像素直接當 source offset；目前實作有 `scale=240` 做位移平滑。

### 3. 圓角與輸出格式互動
- 圓角輸入：`0-100` 整數（range slider）。
- 預設值：`0`。
- 非標準機制（重要）：
- `cornerPercent > 0` 且目前非 PNG 時，自動切換 `outputFormat='image/png'`。
- `cornerPercent === 0` 且目前是 PNG 時，自動切回 `image/jpeg`。
- 原因：圓角需要透明區域，JPEG 不支援 alpha。
- 使用者仍可手動覆蓋格式選擇。

### 4. 壓縮與輸出流程
- 觸發來源：
- 手動按鈕 `開始壓縮`
- `watch([ratio, cornerPercent, outputFormat])`
- `watch([cropOffsetX, cropOffsetY])`
- 必要條件：`imageFile` 與 `imageBitmap` 均存在。
- 核心邏輯：
- 每次壓縮建立 `taskId`，只接受最後一次任務結果（避免競態覆蓋）。
- `canvas.getContext('2d', { alpha: true })` 支援透明背景。
- JPEG 固定 `quality=0.72`；PNG 使用瀏覽器預設。
- 失敗處理：顯示 `壓縮失敗，請稍後再試。`。

### 5. 檔案輸出：下載與分享
- `saveToDevice()`：
- 優先 `showSaveFilePicker`，可自訂檔名與副檔名過濾。
- 使用者取消儲存（`AbortError`）視為正常中止，不顯示錯誤。
- 不支援時 fallback 到 `<a download>`。
- `shareImage()`：
- 若 `navigator.canShare({ files })` 且 `navigator.share` 存在，直接分享檔案。
- 取消分享同樣視為正常中止。
- 不支援時退回下載。

### 6. 壓縮成果顯示
- 指標：
- 原始大小 `originalSizeText`
- 壓縮後大小 `compressedSizeText`
- 節省大小 `savedBytes`
- 節省百分比 `savedPercent`
- 顯示規則：僅在 `processedBlob` 存在時呈現摘要。

### 7. PWA 更新與離線
- `App.vue` 透過 `useRegisterSW` 監看：
- `needRefresh`：顯示「有新版本可更新」+ 更新按鈕
- `offlineReady`：顯示「App 已可離線使用」
- 點擊「立即更新」呼叫 `updateServiceWorker(true)`。
- Workbox fallback：導覽離線時導到 `/offline.html`。

## 查詢參數與請求 Body 規格
本專案目前沒有後端 API，因此：
- Query Params：N/A
- Request Body：N/A

## 錯誤碼與錯誤情境
目前為前端本地流程，無 HTTP 錯誤碼，採 UI 錯誤訊息：
- `讀取圖片失敗，請換一張再試。`
- `壓縮失敗，請稍後再試。`

若未來導入 API，需為每個功能補齊：
- `4xx`（驗證失敗/未授權/資源不存在）
- `5xx`（伺服器例外）
- 穩定錯誤代碼字串（如 `IMAGE_TOO_LARGE`）
