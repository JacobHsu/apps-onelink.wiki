# Vue 元件開發

## 什麼是 Vue 元件？

元件（Component）就是一塊可重複使用的 UI 積木。每個 `.vue` 檔案就是一個元件，裡面包含：

```vue
<template>
  <!-- HTML 結構 -->
</template>

<script setup>
// JavaScript 邏輯
</script>

<style scoped>
/* CSS 樣式（只影響這個元件） */
</style>
```

> `<script setup>` 是 Vue 3 的語法糖，讓你寫更少的程式碼。

---

## 本專案的元件樹

```
pages/index.vue
├── AppFormProfile          ← 名稱、分類輸入
├── AppFormHr               ← 分隔線
├── AppFormSocialLinks      ← App 圖示列表
├── AppFormHr
├── AppFormLinks            ← 連結列表（可拖曳）
└── AppFormPreview          ← 手機預覽框
    └── TemplatesSimple     ← 預覽內容
```

---

## Props：父傳子的資料

Props 讓父元件把資料傳給子元件。

### 範例：`BaseFormSection.vue`

```vue
<!-- components/Base/FormSection.vue -->
<template>
  <div class="md:grid md:grid-cols-3 md:gap-6">
    <div class="md:col-span-1">
      <h3>{{ title }}</h3>        <!-- 使用 props -->
      <p>{{ description }}</p>    <!-- 使用 props -->
    </div>
    <div class="md:col-span-2">
      <slot />                    <!-- 插槽：放子元件傳進來的內容 -->
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  title: { type: String, default: "" },
  description: { type: String, default: "" },
})
</script>
```

使用方式：

```vue
<!-- 父元件 -->
<BaseFormSection title="Profile" description="填寫你的資訊">
  <!-- 這裡的內容會放進 <slot /> -->
  <input type="text" />
</BaseFormSection>
```

**`defineProps` 的規則：**
- 指定型別（`String`、`Number`、`Array`、`Object`）
- 設定預設值（`default`）
- 設定是否必填（`required: true`）

---

## Emit：子傳父的事件

子元件不能直接修改父元件的資料（**單向資料流**原則）。要把資料傳回去，必須用 `emit` 發出事件。

### 範例：`AppFormProfile.vue`

```vue
<script setup>
const props = defineProps(["name", "desc", "image"])
const emit = defineEmits(["update:name", "update:desc"])
</script>

<template>
  <input
    :value="name"
    @input="$emit('update:name', $event.target.value)"
  />
</template>
```

父元件監聽事件：

```vue
<!-- pages/index.vue -->
<app-form-profile
  v-model:name="data.n"
  v-model:desc="data.d"
/>
```

**`v-model:name` 是什麼？**

`v-model:name` 是以下寫法的語法糖：

```vue
<!-- 等同於下面兩行 -->
:name="data.n"
@update:name="data.n = $event"
```

Vue 3 支援多個 `v-model`，所以可以同時綁定 `name` 和 `desc`。

---

## 插槽（Slot）：更靈活的元件

插槽讓你在元件裡預留「空位」，由父元件決定放什麼內容。

### 具名插槽

```vue
<!-- BaseFormSection.vue -->
<template>
  <div>
    <h3>{{ title }}</h3>
    <slot name="helpertext" />   <!-- 具名插槽 -->
    <slot />                     <!-- 預設插槽 -->
  </div>
</template>
```

使用方式：

```vue
<BaseFormSection title="Links">
  <template #helpertext>
    <p>說明文字</p>
  </template>
  <!-- 這裡放進預設插槽 -->
  <input />
</BaseFormSection>
```

---

## Computed：計算屬性

計算屬性會根據響應式資料自動重新計算，並且會**快取結果**（只有依賴的資料改變才重新計算）。

### 範例：`TemplatesSimple.vue`

```vue
<script setup>
const props = defineProps({
  acc: { type: Object, required: true }
})

// 過濾出有效的 App 連結
const socialLinks = computed(() => {
  return (props.acc.apps || [])
    .map(app => ({
      name: app.name,
      url: app.url,
      img: app.logo
    }))
    .filter(link => link.url)  // 過濾掉沒有 URL 的
})

// 判斷是否沒有任何 App
const allSocialLinksAreEmpty = computed(() => {
  return socialLinks.value.length === 0
})
</script>
```

**`computed` vs 普通函式的差別：**

```vue
<!-- 方法：每次渲染都重新執行 -->
<p>{{ getLinks() }}</p>

<!-- computed：資料沒變就用快取，效能更好 -->
<p>{{ socialLinks }}</p>
```

---

## `defineExpose`：讓父元件存取子元件的方法

`<script setup>` 預設所有東西都是私有的，如果要讓外部（父元件或測試）存取，要明確暴露：

```vue
<!-- AppFormLinks.vue -->
<script setup>
const removeLink = (link) => { /* ... */ }
const appendLink = () => { /* ... */ }

// 讓測試可以呼叫這些函式
defineExpose({ removeLink, appendLink })
</script>
```

---

## 本專案的 `pages/index.vue` 完整解析

```vue
<script setup>
// useAppData 來自 composables/，Nuxt 自動 import
const { demoData } = useAppData()

// ref 建立響應式資料
const data = ref({
  n: "",    // name
  d: "",    // description
  i: "",    // image
  apps: [], // app 列表
  ls: [],   // links 列表
})

// 填入示範資料的函式
const fillDemoData = (type) => {
  data.value = demoData[type]
}

// 頁面載入時預設填入 AI 類別
fillDemoData('ai')
</script>
```

---

## 重點問答

**Q1：Vue 3 的 `<script setup>` 和 Vue 2 的 `export default {}` 有什麼差別？**

> `<script setup>` 是 Composition API 的語法糖，宣告的變數自動暴露給 template，不需要 `return`，也不需要 `this`。本專案所有元件都用這個寫法，例如 `Profile.vue` 只需要 `defineProps` 和 `defineEmits` 兩行就完成元件宣告，非常簡潔。

**Q2：為什麼子元件不能直接修改 props？**

> 這是 Vue 的「單向資料流」原則，讓資料流向清晰可追蹤。本專案 `Links.vue` 的 `removeLink` 是好例子：它不直接修改 `props.modelValue`，而是用 `filter` 建立新陣列後透過 `emit('update:modelValue')` 交給父元件決定是否更新。測試檔 `Links.test.ts` 也特別驗證了「原始陣列不應該被修改」。

**Q3：`v-model` 和 `v-bind` + `v-on` 有什麼差別？**

> `v-model` 是 `v-bind`（`:value`）+ `v-on`（`@input`）的語法糖，兩者功能等價，但寫法有差異：
>
> | 寫法 | 範例 |
> |------|------|
> | `v-model` | `<input v-model="name" />` |
> | `v-bind` + `v-on` | `<input :value="name" @input="name = $event.target.value" />` |
>
> `v-model` 讓程式碼更簡潔；手動用 `v-bind` + `v-on` 則可以在事件觸發時加入額外邏輯（如格式化、驗證）。本專案 `Profile.vue` 就是刻意用手動寫法來做跨元件的雙向綁定，讓 `$emit` 的時機和資料轉換更明確。
>
> **補充：`v-bind` 和 `v-on` 的縮寫**
>
> | 完整寫法 | 縮寫 |
> |----------|------|
> | `v-bind:value="name"` | `:value="name"` |
> | `v-on:input="handler"` | `@input="handler"` |
>
> 縮寫在實務上更常見，效果完全相同。
