# codepecker-ai

Vue 3 + Vite + TypeScript 單頁前端。

## 需求

- Node 24
- pnpm 10（可用 corepack：`corepack enable`）

## 常用指令

```sh
pnpm install      # 安裝依賴
pnpm dev          # 啟動開發伺服器
pnpm build        # 型別檢查並建置
pnpm preview      # 預覽建置結果
pnpm lint         # ESLint 檢查並自動修正
pnpm format       # Prettier 格式化 src/
pnpm type-check   # TypeScript 型別檢查
```

開發伺服器的網址是 `http://localhost:5173/codepecker-ai/`（`vite.config.ts` 的 `base` 設為 `/codepecker-ai/`）。

## 部署

push 到 `main` 後，GitHub Actions（`.github/workflows/deploy.yml`）會建置並部署到 GitHub Pages：<http://ballfish.io/codepecker-ai/>

第一次使用前，需到 repo 的 Settings → Pages，把 Source 設為「GitHub Actions」。
