# PicKit-v1

使用 `Vite + Vue 3 + Tailwind CSS v4` 開發，並已啟用基礎 PWA 能力。

## 技術棧

- Vite 8
- Vue 3
- Vue Router
- Pinia
- Tailwind CSS v4
- vite-plugin-pwa

## 環境需求

- Node.js `^20.19.0` 或 `>=22.12.0`

## 開發指令

```bash
npm install
npm run dev
```

## 建置與預覽

```bash
npm run build
npm run preview
```

## Lint / Format

```bash
npm run lint
npm run format
```

## PWA 行為

- 會產生並註冊 Service Worker（`autoUpdate`）
- 提供 Web App Manifest（`public/manifest.webmanifest`）
- 離線導覽時會 fallback 到 `public/offline.html`

## 部署注意

- 需使用 HTTPS（localhost 開發環境除外）以完整啟用 PWA 功能
- 部署後可在瀏覽器 DevTools 的 Application 分頁確認 Manifest 與 Service Worker 狀態

## 部署到 GitHub Pages

1. 確認 repository 名稱為 `PicKit-v1`（本專案已配置 `base: /PicKit-v1/`）。
2. 到 GitHub repository 的 `Settings > Pages`，將 `Source` 設為 `GitHub Actions`。
3. push 到 `main` 後，會自動觸發 `.github/workflows/deploy.yml` 並部署 `dist/`。
