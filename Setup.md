# 環境建置

## 前置需求

開始之前，你需要安裝：

1. **Node.js**（建議 v18 或 v20）
   - 下載：https://nodejs.org/
   - 確認安裝成功：`node -v`

2. **pnpm**（本專案使用的套件管理器）
   ```bash
   npm install -g pnpm
   # 確認：pnpm -v
   ```

---

## 從空白專案開始

### 步驟 1：建立 Nuxt 3 專案

```bash
npx nuxi@latest init my-onelink
cd my-onelink
```

Nuxi 是 Nuxt 官方的 CLI 工具，會幫你產生基礎的專案結構：

```
my-onelink/
├── app.vue          # 根元件
├── nuxt.config.ts   # 設定檔
├── package.json
└── tsconfig.json
```

### 步驟 2：安裝本專案的相依套件

```bash
pnpm add @headlessui/vue floating-vue js-base64 vuedraggable
pnpm add -D @nuxtjs/tailwindcss nuxt-icon @vueuse/nuxt @nuxtjs/color-mode
pnpm add -D vitest @vitest/coverage-v8 @vue/test-utils @nuxt/test-utils happy-dom
```

### 步驟 3：設定 nuxt.config.ts

```ts
// nuxt.config.ts
export default ({
    modules: ['@nuxtjs/tailwindcss', 'nuxt-icon', '@vueuse/nuxt'],
    build: {
        transpile: ["@headlessui/vue"],
    },
    colorMode: {
        classSuffix: '',
    },
    compatibilityDate: '2024-12-23',
})
```

**每個設定的意思：**

- `modules`：啟用 Nuxt 模組，讓 Tailwind、Icon、VueUse 自動整合
- `build.transpile`：Headless UI 需要被 Nuxt 的 bundler 轉換才能正常運作
- `colorMode.classSuffix: ''`：讓深色模式 class 是 `dark` 而不是 `dark-mode`
- `compatibilityDate`：告訴 Nuxt 使用哪個版本的預設設定

### 步驟 4：啟動開發伺服器

```bash
pnpm dev
```

開啟瀏覽器到 `http://localhost:3000`，看到畫面就成功了！

---

## 複製本專案

如果你要直接使用本專案：

```bash
git clone https://github.com/jacobhsu/apps-onelink.git
cd apps-onelink
pnpm install --shamefully-hoist
pnpm dev
```

> `--shamefully-hoist` 是 pnpm 的特殊選項，讓 node_modules 結構與 npm 相容，某些套件需要這個才能正常運作。

---

## 常見錯誤排除

### 錯誤：`Cannot find module '@headlessui/vue'`

```bash
# 確認在 nuxt.config.ts 的 build.transpile 裡有加上
build: {
    transpile: ["@headlessui/vue"],
}
```

### 錯誤：Node.js 版本不符

Vercel 部署時需要指定 Node.js 版本，本專案使用 Node.js 18。
在 `package.json` 加上：

```json
{
  "engines": {
    "node": ">=18.0.0"
  }
}
```

---

## 目錄結構說明

Nuxt 3 有幾個特殊目錄，**放進去的檔案會被自動處理**：

| 目錄 | 作用 |
|------|------|
| `pages/` | 每個 `.vue` 檔案自動成為一個路由 |
| `components/` | 元件自動 import，不需要手動 `import` |
| `composables/` | Composable 函式自動 import |
| `public/` | 靜態檔案（圖片、favicon 等） |
| `assets/` | 會被打包處理的靜態資源（CSS、圖片） |

---

## 重點問答

**Q1：pnpm 和 npm 有什麼差別？**

> pnpm 使用硬連結共用套件，同一個套件只存一份，速度更快、空間更省；並且有嚴格的依賴隔離，避免「幽靈依賴」。本專案用 `pnpm install --shamefully-hoist` 安裝，加上這個 flag 是因為部分套件（如 `@headlessui/vue`）需要扁平的 node_modules 才能正常運作。

**Q2：Nuxt 的 auto-import 是什麼意思？**

> Nuxt 會自動掃描 `components/`、`composables/` 等目錄，讓裡面的內容不需要寫 `import` 就能直接使用。本專案 `pages/index.vue` 直接呼叫 `useAppData()`（來自 `composables/useAppData.ts`）和 `ref()`，完全沒有 import 宣告。

**Q3：`nuxt.config.ts` 裡的 `modules` 和 `plugins` 有什麼差別？**

> `modules` 在建置階段執行，可以修改 Nuxt 本身的行為，例如加入 auto-import、設定路由；`plugins` 在執行階段載入，只是在 Vue 啟動時跑一段程式碼，無法改變建置行為。本專案只用到 `modules`，註冊了 `@nuxtjs/tailwindcss`、`nuxt-icon`、`@vueuse/nuxt`；沒有用到 `plugins`，因為這三個套件都需要深度整合建置流程，用 plugin 做不到。
