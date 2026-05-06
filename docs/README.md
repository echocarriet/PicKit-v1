# docs/README.md

## 項目介紹
PicKit-v1 是以 Vue 3 建立的前端 PWA，提供行動裝置優先的圖片處理流程：上傳圖片、選擇裁切比例、調整圓角、輸出 JPEG/PNG、下載或分享。整體設計重點是「不依賴後端」，所有影像運算都在使用者瀏覽器本機完成。

## 技術棧
- `Vite 8`：打包、開發伺服器、插件系統
- `Vue 3 (Composition API + <script setup>)`：畫面與狀態管理
- `Vue Router`：路由容器（目前只有 `/`）
- `Pinia`：狀態管理基礎設施（目前僅保留模板 store）
- `Tailwind CSS v4`：UI 樣式
- `vite-plugin-pwa` + Workbox：Service Worker、快取與離線 fallback

## 快速開始
```bash
npm install
npm run dev
```

開啟開發站：
```bash
# Vite 預設
http://localhost:5173
```

## 建置與預覽
```bash
npm run build
npm run preview
```

## 常用指令表
| 指令 | 作用 | 何時使用 |
| --- | --- | --- |
| `npm run dev` | 啟動開發模式與 HMR | 日常開發 |
| `npm run build` | 產生正式版 `dist/` | 發版前驗證 |
| `npm run preview` | 本機預覽正式版 | 檢查 PWA/快取行為 |
| `npm run lint` | 依序執行 `lint:oxlint`、`lint:eslint` | PR 前品質檢查 |
| `npm run format` | 格式化 `src/` | 提交前整理程式風格 |

## 文件索引表
| 文件 | 內容 |
| --- | --- |
| `docs/ARCHITECTURE.md` | 架構、目錄用途、啟動流程、資料流、PWA 流程 |
| `docs/DEVELOPMENT.md` | 命名規範、模組規則、環境變數、擴充流程、計畫歸檔 |
| `docs/FEATURES.md` | 功能行為、參數規格、錯誤情境、狀態 |
| `docs/TESTING.md` | 現況測試策略、未來測試落地規範 |
| `docs/CHANGELOG.md` | 專案變更紀錄 |
| `AGENTS.md` | 協作代理快速規則與文件入口 |

## 現況邊界
- 目前**沒有後端 API**、**沒有資料庫**、**沒有會員認證**。
- 若新增任何 API/DB/Auth，需同步更新 `ARCHITECTURE.md`（路由/授權/schema）與 `FEATURES.md`（錯誤碼/業務流程）。
