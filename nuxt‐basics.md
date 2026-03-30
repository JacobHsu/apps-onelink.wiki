# Nuxt 3 核心概念

## 什麼是 Nuxt？

Nuxt 是建立在 Vue 3 之上的框架。如果 Vue 是蓋房子的磚頭，Nuxt 就是已經規劃好格局的建築藍圖——它幫你決定好「頁面放哪裡、路由怎麼設定、元件怎麼引用」，讓你專注在功能開發。

---

## 核心概念一：檔案路由（File-based Routing）

Nuxt 的路由是**自動的**。你在 `pages/` 目錄下建立的每個 `.vue` 檔，就自動成為一個路由：

```
pages/
├── index.vue      → /          （首頁）
├── about.vue      → /about
└── users/
    └── [id].vue   → /users/123  （動態路由）
```

本專案只有一個頁面：

```
pages/
└── index.vue      → /
```

**好處：** 不需要手動建立 `router.js`，目錄結構就是路由結構，一目了然。

---

## 核心概念二：自動 Import（Auto Import）

這是 Nuxt 3 最方便的功能之一。在 Vue 元件裡，你通常需要這樣寫：

```vue
<!-- 沒有 Nuxt 的寫法 -->
<script setup>
import { ref, computed } from 'vue'
import { useAppData } from '~/composables/useAppData'
import MyComponent from '~/components/MyComponent.vue'
</script>
```

有了 Nuxt，這些 import 全部可以省略：

```vue
<!-- Nuxt 的寫法 -->
<script setup>
// ref、computed 自動可用（Vue 內建）
// useAppData 自動可用（在 composables/ 目錄下）
// MyComponent 自動可用（在 components/ 目錄下）

const { demoData } = useAppData()
const count = ref(0)
</script>
```

**本專案的 `pages/index.vue` 完全沒有 import 語句**，全部依靠 Nuxt 的自動 import。

---

## 核心概念三：`useState`

`useState` 是 Nuxt 提供的狀態管理函式，用來建立**跨元件共享的響應式狀態**。

```ts
// composables/useAppData.ts
export const useAppData = () => {
  const cachedDemoData = useState("demoData", () => {
    return demoData  // 初始值
  })

  return {
    demoData: cachedDemoData.value,
  }
}
```

**`useState` vs `ref` 的差別：**

| | `ref` | `useState` |
|--|-------|------------|
| 作用範圍 | 單一元件內 | 整個應用程式（跨元件） |
| 伺服器端 | 每次請求都是新的 | 可在 SSR 和客戶端之間共享 |
| 用途 | 本地狀態 | 全域共享狀態 |

本專案用 `useState` 快取示範資料，避免每次呼叫 `useAppData()` 都重新建立一份資料。

---

## 核心概念四：`nuxt.config.ts` 設定

```ts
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

逐一解釋：

**`modules`**
啟用第三方 Nuxt 模組。每個模組會在建置時自動設定好相關功能：
- `@nuxtjs/tailwindcss`：自動設定 Tailwind，包含 PostCSS 設定
- `nuxt-icon`：讓你用 `<Icon name="..." />` 直接使用數千個 icon
- `@vueuse/nuxt`：讓 VueUse 的所有 composable 也自動 import

**`build.transpile`**
某些 npm 套件發布的是 ESM 格式，需要 Nuxt 的 bundler 轉換才能正確運作。`@headlessui/vue` 需要加入這個清單。

**`compatibilityDate`**
Nuxt 用這個日期決定使用哪些「預設最佳實踐」。設定一個明確的日期讓行為可預期，不會因 Nuxt 更新而意外改變。

---

## 元件命名規則

Nuxt 的 auto-import 會根據目錄結構自動加上前綴：

```
components/
├── AppForm/
│   └── Profile.vue    → <AppFormProfile />
├── Base/
│   └── FormSection.vue → <BaseFormSection />
└── Templates/
    └── Simple.vue      → <TemplatesSimple />
```

所以在 `pages/index.vue` 裡可以直接寫：

```vue
<app-form-profile v-model:name="data.n" />
<!-- 等同於 <AppFormProfile v-model:name="data.n" /> -->
```

> Vue 支援 PascalCase 和 kebab-case 兩種寫法，效果相同。

---

## 重點問答

**Q1：Nuxt 3 和 Nuxt 2 有什麼主要差別？**

> Nuxt 3 底層從 Webpack 換成 Vite，速度快很多；框架從 Vue 2 Options API 升級到 Vue 3 Composition API；並引入 Nitro 伺服器引擎，支援更多部署目標。本專案的 `nuxt.config.ts` 用的是 Nuxt 3 專屬語法，像 `compatibilityDate`、`@vueuse/nuxt` 這些在 Nuxt 2 都不存在。

**Q2：`<NuxtLink>` 和 `<a>` 標籤有什麼差別？**

> `<NuxtLink>` 透過 Vue Router 做 SPA 導航，不會重新載入頁面；`<a>` 則是完整頁面跳轉。本專案 `Templates/Simple.vue` 同時用了兩種：App 圖示連結（外部網址，跳到 App Store）用 `<a target="_blank">`，使用者自訂的 Links 區塊用 `<nuxt-link target="_blank">`。

**Q3：什麼是 SSR？Nuxt 預設是 SSR 嗎？**

> SSR 是在伺服器端先把 HTML 渲染好再傳給瀏覽器，好處是 SEO 好、首次載入快。Nuxt 預設是 SSR，但本專案部署時跑的是 `pnpm run generate`，產生靜態 HTML，屬於 SSG 模式，部署到 GitHub Pages 不需要伺服器。
