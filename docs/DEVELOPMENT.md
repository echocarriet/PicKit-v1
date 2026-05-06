# DEVELOPMENT.md

## 開發規範
- 以 `Composition API + <script setup>` 為主，不混用 Options API。
- 新增 UI 狀態優先使用 `ref/computed/watch`；跨頁共享才引入 Pinia store。
- 功能提交前至少執行一次：`npm run lint` + `npm run build`。
- PWA 行為改動需同時檢查：`vite.config.js`、`App.vue`、`public/offline.html`。

## 命名規則對照表
| 類型 | 規則 | 範例 |
| --- | --- | --- |
| Vue 組件檔名 | PascalCase | `HomeView.vue` |
| composable | `useXxx` | `useImageCompression.js`（未來建議） |
| 一般變數 | camelCase | `processedBlob` |
| 常數 | UPPER_SNAKE_CASE | `FORMAT_OPTIONS` |
| 函式 | 動詞開頭 camelCase | `compressImage`, `saveToDevice` |
| CSS 類別 | Tailwind utility 優先 | `bg-slate-50` |

## 模組系統說明
- 專案採 ESM（`package.json` 中 `"type": "module"`）。
- path alias：`@` 指向 `./src`（設定於 `vite.config.js`）。
- 路由採 `createWebHistory(import.meta.env.BASE_URL)`；若部署到子路徑，需同步調整 Vite base。

## 新增 API / middleware / DB 的步驟
目前專案無後端，以下為未來擴充標準流程：
1. 在 `docs/plans/` 建立計畫檔，定義 API 契約與錯誤碼。
2. 選定後端框架（如 Express/Fastify/Nest）並建立 `server/` 目錄。
3. 定義 middleware 順序：`request-id` -> `logging` -> `auth` -> `validation` -> `handler` -> `error handler`。
4. 導入 DB/ORM（如 PostgreSQL + Prisma），先建 migration 再上業務。
5. 在 `ARCHITECTURE.md` 補齊路由表、授權規則、schema。
6. 在 `FEATURES.md` 補齊每個端點行為與錯誤情境。

## 環境變數表
目前無 `.env` 依賴，執行所需參數由 Vite 預設與瀏覽器 API 提供。

| 變數 | 用途 | 必要性 | 預設值 |
| --- | --- | --- | --- |
| N/A | 目前未定義環境變數 | N/A | N/A |

未來若新增，請遵守：
- 前端可見值必須以 `VITE_` 前綴。
- 機密（API key）不得直接放前端 bundle。

## JSDoc 格式說明與範例
目前核心函式在 `HomeView.vue`，建議針對複雜邏輯補 JSDoc（例如裁切矩形計算、壓縮流程）。

範例：
```js
/**
 * 根據來源尺寸與目標比例計算裁切區域與輸出尺寸。
 * @param {number} width - 原圖寬
 * @param {number} height - 原圖高
 * @param {'original'|'9:16'|'3:4'|'4:5'|'1:1'} ratioValue - 目標比例
 * @returns {{sx:number, sy:number, sw:number, sh:number, tw:number, th:number}}
 */
function getCropRect(width, height, ratioValue) {}
```

## 計畫歸檔流程
計畫檔案命名格式：`YYYY-MM-DD-<feature-name>.md`
計畫文件結構：`User Story -> Spec -> Tasks`
功能完成後：移至 `docs/plans/archive/`
更新 `docs/FEATURES.md` 和 `docs/CHANGELOG.md`

補充執行規則：
1. 開工前在 `docs/plans/` 建立新檔並標示狀態 `Draft/In Progress`。
2. PR 合併當日更新計畫為 `Done`，並搬移到 `archive/`。
3. 若中止，狀態標記 `Cancelled` 並加上原因，仍需歸檔。
