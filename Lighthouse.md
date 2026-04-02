# Lighthouse 品質審查

## 什麼是 Lighthouse？

Lighthouse 是 Google 開發的網站品質檢測工具，能自動分析網頁的：

| 指標 | 說明 |
|------|------|
| **Performance** | 載入速度、渲染效能 |
| **Accessibility** | 無障礙設計（色彩對比、螢幕閱讀器支援） |
| **Best Practices** | 安全性、現代 Web 標準 |
| **SEO** | 搜尋引擎優化基礎設定 |

每項分數 0–100，通常以 90+ 為目標。

---

## 本專案使用的工具：unlighthouse

[unlighthouse](https://unlighthouse.dev) 是基於 Lighthouse 的 CLI 工具，差異在於：

- 一般 Lighthouse：**單頁**檢測
- unlighthouse：**全站所有路由**自動掃描，並產生統一報告介面

---

## 執行方式

### 重要：dev 模式不能測效能

`pnpm dev` 是開發模式，包含 HMR、Vue DevTools、未壓縮的程式碼，效能數字完全失真，**不適合用來測 Lighthouse**。

| 指令 | 用途 | 能測 Lighthouse？ |
|------|------|-----------------|
| `pnpm dev` | 開發中即時預覽 | ❌ 數字不準 |
| `pnpm build` | 產出 production 版本 | — |
| `pnpm preview` | 跑 build 產出的本地伺服器 | ✅ 數字準確 |

`pnpm preview` 等同於模擬正式部署，有壓縮、tree-shaking、CSS purge，測出來的才是真實分數。

### 正確測試流程

```bash
# 步驟 1：產出 production build
pnpm build

# 步驟 2：啟動 preview 伺服器
pnpm preview

# 步驟 3：另開終端，執行掃描
npx unlighthouse --site http://localhost:3000 --reporter json
```

### 掃描已部署站台（最準確）

```bash
npx unlighthouse --site https://your-site.com
```

執行後會自動開啟瀏覽器，顯示互動式報告。

### 掃描已部署站台

```bash
npx unlighthouse --site https://your-site.com
```

### 匯出報告

預設只開啟瀏覽器介面，若需要保留報告檔案：

```bash
# 匯出 HTML 報告（可用瀏覽器開啟）
npx unlighthouse --site http://localhost:3000 --reporter html

# 匯出 JSON 報告（供程式解析）
npx unlighthouse --site http://localhost:3000 --reporter json

# 同時匯出 HTML + JSON
npx unlighthouse --site http://localhost:3000 --reporter html --reporter json
```

報告預設輸出至 `.unlighthouse/` 目錄：

```
.unlighthouse/
├── reports/
│   ├── index.html     ← 開啟此檔案查看完整報告
│   └── ...
└── results.json
```

> 建議將 `.unlighthouse/` 加入 `.gitignore`，避免報告檔案被提交到版本庫。

---

## 何時執行

| 時機 | 說明 |
|------|------|
| 重大 PR 合併前 | 確認新功能沒有拖慢效能 |
| 部署後 | 驗證線上環境分數正常 |
| UI 大幅修改後 | 確認無障礙設計沒有退步 |

---

## 與測試的差異

Lighthouse **不是測試**，不測試功能對不對，而是測試「使用者體驗好不好」。

| | 測試（Vitest） | Lighthouse |
|-|--------------|------------|
| 目的 | 功能正確性 | 體驗品質 |
| 執行時機 | 每次 commit | 部署前/後 |
| 結果 | pass / fail | 分數 0–100 |
