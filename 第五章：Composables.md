# Composables 設計

## 什麼是 Composable？

Composable（組合式函式）是 Vue 3 引入的概念，用來**封裝可重用的邏輯**。

最簡單的理解：**一個以 `use` 開頭、回傳響應式資料或方法的函式。**

```js
// 最簡單的 composable
export const useCounter = () => {
  const count = ref(0)
  const increment = () => count.value++
  return { count, increment }
}

// 在任何元件使用
const { count, increment } = useCounter()
```

---

## 為什麼需要 Composable？

假設你有兩個頁面都需要「取得 App 資料」的邏輯。

**沒有 Composable（重複程式碼）：**

```vue
<!-- pages/index.vue -->
<script setup>
import { demoData } from '~/composables/data/appCategories'
const cachedData = useState("demoData", () => demoData)
</script>

<!-- pages/share.vue -->
<script setup>
// 同樣的邏輯又寫一次 😢
import { demoData } from '~/composables/data/appCategories'
const cachedData = useState("demoData", () => demoData)
</script>
```

**有了 Composable（邏輯集中）：**

```vue
<!-- pages/index.vue -->
<script setup>
const { demoData } = useAppData()  // 一行搞定 ✅
</script>

<!-- pages/share.vue -->
<script setup>
const { demoData } = useAppData()  // 一行搞定 ✅
</script>
```

---

## 本專案的 `useAppData`

```ts
// composables/useAppData.ts
import type { AppItem, SocialLink, AppCategory } from "./data/appCategories"
import { demoData } from "./data/appCategories"

export const useAppData = () => {
  // useState 確保資料在整個應用中只初始化一次
  const cachedDemoData = useState<Record<string, AppCategory>>("demoData", () => {
    return demoData
  })

  return {
    demoData: cachedDemoData.value,
  }
}
```

**設計分析：**

1. **用 `useState` 而不是 `ref`**
   - `demoData` 是靜態資料，但用 `useState` 確保多個元件呼叫 `useAppData()` 時，拿到的是同一份資料的引用，不會重複建立。

2. **資料和邏輯分離**
   - 靜態資料放在 `composables/data/appCategories.ts`
   - 存取邏輯放在 `composables/useAppData.ts`
   - 元件只需要知道「呼叫 `useAppData()` 就能拿到資料」

3. **TypeScript 型別**
   - `useState<Record<string, AppCategory>>(...)` 明確告訴 TypeScript 這個 state 的型別

---

## TypeScript 型別定義

```ts
// composables/data/appCategories.ts

export interface AppItem {
  name: string   // App 名稱
  logo: string   // App 圖示 URL
  url: string    // App Store 連結
}

export interface SocialLink {
  l: string   // Label（顯示文字）
  i: string   // Icon（圖示 URL）
  u: string   // URL（連結）
}

export interface AppCategory {
  n: string          // name（分類名稱）
  d: string          // description（說明）
  i: string          // image（分類圖示）
  apps: AppItem[]    // App 列表
  ls: SocialLink[]   // 社交連結列表
}
```

> **為什麼屬性用縮寫（`n`、`d`、`i`）？**
> 因為這些資料最終會被 Base64 編碼存入 URL，縮短屬性名稱可以讓 URL 更短。

---

## Composable vs Component vs Utility Function

新手常搞混這三者的差別：

| | Composable | Component | Utility Function |
|--|-----------|-----------|-----------------|
| 包含 | 邏輯 + 響應式資料 | 邏輯 + UI 模板 | 純邏輯 |
| 回傳 | 響應式資料、方法 | 渲染出 HTML | 計算結果 |
| 例子 | `useAppData()` | `<AppFormProfile />` | `formatDate()` |
| 響應式 | ✅ | ✅ | ❌ |

**判斷標準：**
- 有 UI 模板 → Component
- 有響應式狀態、需要跨元件共享 → Composable
- 純函式計算，不需要響應式 → Utility Function

---

## 實作練習：建立自己的 Composable

假設你想追蹤使用者有沒有填寫任何資料：

```ts
// composables/useFormState.ts
export const useFormState = (data: Ref<{ n: string, apps: any[] }>) => {
  // computed 依賴 data，data 改變時自動重新計算
  const isEmpty = computed(() => {
    return !data.value.n && data.value.apps.length === 0
  })

  const hasProfile = computed(() => {
    return !!data.value.n
  })

  return { isEmpty, hasProfile }
}
```

使用：

```vue
<script setup>
const data = ref({ n: '', apps: [] })
const { isEmpty, hasProfile } = useFormState(data)
</script>

<template>
  <p v-if="isEmpty">請先填寫資料</p>
</template>
```

---

## 重點問答

**Q1：Composable 和 Vue 2 的 Mixin 有什麼差別？**

> Mixin 把邏輯直接合併進元件，來源不透明、容易命名衝突。Composable 用函式呼叫，回傳值明確，可以解構重命名。本專案的 `useAppData()` 就是 Composable，`pages/index.vue` 用 `const { demoData } = useAppData()` 清楚知道 `demoData` 從哪來，如果是 Mixin 就完全看不出來。

**Q2：`useState` 在 SSR 環境下有什麼特別的行為？**

> 一般的 `ref` 在 SSR 後狀態不會傳給客戶端，客戶端會重新初始化造成閃爍（hydration mismatch）。`useState` 會把伺服器端狀態序列化後帶給客戶端，兩端保持一致。本專案 `useAppData.ts` 用 `useState("demoData", () => demoData)` 而不是 `ref`，就是為了在 SSR 環境下狀態能正確同步。

**Q3：如何決定一個功能要寫成 Composable 還是直接寫在元件裡？**

> 如果邏輯只在一個地方用，寫在元件裡就好。本專案把 demo 資料初始化抽成 `useAppData`，有兩個理由：1) 資料結構複雜，抽出來讓 `pages/index.vue` 的 `<script setup>` 保持乾淨；2) 可以獨立測試，`tests/unit/useAppData.test.ts` 直接 import 這個 composable 測試，不需要掛載任何元件。
