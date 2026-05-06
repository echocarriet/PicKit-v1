# TESTING.md

## 測試現況
- 目前專案尚未建立自動化測試檔案（無 Vitest/Cypress/Playwright 設定）。
- 現階段主要依賴手動驗證與 lint/build 檢查。

## 測試檔案表
| 檔案 | 類型 | 狀態 |
| --- | --- | --- |
| N/A | N/A | 尚未建立 |

## 執行順序與依賴關係（現況）
1. `npm run lint`：先修正語法/規範問題。
2. `npm run build`：驗證打包與型態相容性（含 PWA 打包流程）。
3. `npm run preview`：手動驗證功能與離線/更新提示。

## 手動測試清單（最低門檻）
1. 上傳 JPEG/PNG，各至少 1 張。
2. 切換所有比例選項，確認預覽與輸出尺寸正確。
3. 圓角從 0 拉到 100，檢查格式自動切換規則。
4. 手動將格式改為 JPEG/PNG，確認輸出可下載。
5. 於可支援裝置測試分享；不支援時應自動下載。
6. 模擬離線後重整，應出現 `offline.html`。
7. 觸發 SW 更新流程，檢查「立即更新」按鈕有效。

## 輔助函式說明（現有可測核心）
目前這些函式在 `HomeView.vue` 內，建議抽成可單測模組：
- `formatBytes(bytes)`：位元組格式化
- `parseRatio(value)`：比例字串轉數值
- `getCropRect(width, height, ratioValue)`：裁切矩形計算
- `getOutputFileName()`：輸出檔名生成

## 撰寫新測試的步驟與範例
建議新增 `Vitest + @vue/test-utils`：
1. 安裝測試依賴。
2. 將純函式抽到 `src/composables/` 或 `src/utils/`。
3. 建立單元測試先覆蓋純邏輯，再補組件互動測試。
4. 對 Web API（`createImageBitmap`, `showSaveFilePicker`, `navigator.share`）做 mock。

範例（概念）：
```js
import { describe, expect, it } from 'vitest'
import { getCropRect } from '@/utils/image'

describe('getCropRect', () => {
  it('returns full image when ratio is original', () => {
    const rect = getCropRect(1000, 500, 'original', 0, 0)
    expect(rect).toMatchObject({ sx: 0, sy: 0, sw: 1000, sh: 500 })
  })
})
```

## 常見陷阱
- Canvas/Bitmap 在 Node 測試環境不可直接使用，需 mock 或轉 E2E。
- `navigator.share` 與 `showSaveFilePicker` 在桌面瀏覽器支援度不一，測試需分支驗證。
- `watch` 觸發會導致多次壓縮任務，若沒檢查 `compressTaskId` 容易出現競態錯誤。
