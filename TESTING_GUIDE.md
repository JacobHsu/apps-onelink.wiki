# 📚 測試指南 - Testing Guide

本指南將教你如何在這個 Nuxt 3 專案中撰寫和執行測試。

## 🎯 測試框架概覽

本專案使用以下測試工具：

- **Vitest**: 快速、現代的測試框架（完美支援 Vite/Nuxt 3）
- **@vue/test-utils**: Vue 官方的組件測試工具
- **@nuxt/test-utils**: Nuxt 特定功能的測試工具
- **happy-dom**: 輕量級的 DOM 環境模擬

## 📁 測試檔案結構

```
tests/
├── unit/              # 單元測試
│   └── useAppData.test.ts
├── components/        # 組件測試
│   ├── Loading.test.ts
│   └── FormSection.test.ts
└── e2e/              # E2E 測試（待建立）
```

## 🚀 快速開始

### 執行測試

```bash
# 運行所有測試（監聽模式）
pnpm test

# 運行測試一次（CI 模式）
pnpm test:run

# 運行測試並查看覆蓋率
pnpm test:coverage

# 使用視覺化 UI 運行測試
pnpm test:ui
```

### 監聽模式快捷鍵

當你執行 `pnpm test` 後，可以使用以下快捷鍵：

- `a` - 運行所有測試
- `f` - 只運行失敗的測試
- `u` - 更新快照
- `p` - 按文件名過濾
- `t` - 按測試名稱過濾
- `q` - 退出

## 📝 撰寫測試

### 1. 單元測試（Composables / 工具函數）

**位置**: `tests/unit/`

**範例**: 測試 composable

```typescript
import { describe, it, expect } from 'vitest'
import { useMyComposable } from '~/composables/useMyComposable'

describe('useMyComposable', () => {
  it('應該返回正確的值', () => {
    // Arrange（準備）: 設置測試數據
    const { data } = useMyComposable()

    // Act（執行）: 如果需要的話，執行某些操作
    // ...

    // Assert（斷言）: 驗證結果
    expect(data).toBeDefined()
  })
})
```

### 2. 組件測試

**位置**: `tests/components/`

**範例**: 測試簡單組件

```typescript
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import MyComponent from '~/components/MyComponent.vue'

describe('MyComponent.vue', () => {
  it('應該渲染組件', () => {
    const wrapper = mount(MyComponent)
    expect(wrapper.exists()).toBe(true)
  })
})
```

**範例**: 測試帶 Props 的組件

```typescript
it('應該顯示傳入的 title', () => {
  const wrapper = mount(MyComponent, {
    props: {
      title: '測試標題'
    }
  })

  expect(wrapper.text()).toContain('測試標題')
})
```

**範例**: 測試帶 Slots 的組件

```typescript
it('應該渲染 slot 內容', () => {
  const wrapper = mount(MyComponent, {
    slots: {
      default: '<div class="my-content">測試內容</div>'
    }
  })

  expect(wrapper.find('.my-content').text()).toBe('測試內容')
})
```

**範例**: 測試用戶互動

```typescript
it('點擊按鈕應該觸發事件', async () => {
  const wrapper = mount(MyButton)

  // 觸發點擊事件
  await wrapper.find('button').trigger('click')

  // 驗證事件被發出
  expect(wrapper.emitted('click')).toBeTruthy()
})
```

**範例**: 測試 v-model

```typescript
it('輸入應該更新值', async () => {
  const wrapper = mount(MyInput, {
    props: {
      modelValue: ''
    }
  })

  const input = wrapper.find('input')
  await input.setValue('新值')

  // 驗證 update:modelValue 事件被發出
  expect(wrapper.emitted('update:modelValue')[0]).toEqual(['新值'])
})
```

### 3. 常用的斷言（Assertions）

```typescript
// 基本斷言
expect(value).toBe(expected)                // 嚴格相等 ===
expect(value).toEqual(expected)             // 深度相等
expect(value).toBeTruthy()                  // 真值
expect(value).toBeFalsy()                   // 假值
expect(value).toBeDefined()                 // 已定義
expect(value).toBeNull()                    // null
expect(value).toBeUndefined()               // undefined

// 數字斷言
expect(value).toBeGreaterThan(3)            // 大於
expect(value).toBeGreaterThanOrEqual(3.5)   // 大於等於
expect(value).toBeLessThan(5)               // 小於
expect(value).toBeLessThanOrEqual(4.5)      // 小於等於
expect(0.1 + 0.2).toBeCloseTo(0.3)          // 浮點數近似相等

// 字串斷言
expect(string).toContain('substring')       // 包含子字串
expect(string).toMatch(/regex/)             // 符合正則表達式

// 陣列/物件斷言
expect(array).toContain(item)               // 包含項目
expect(array).toHaveLength(3)               // 長度
expect(object).toHaveProperty('key')        // 有屬性
expect(object).toHaveProperty('key', 'value') // 有屬性及值

// DOM 斷言（使用 @vue/test-utils）
expect(wrapper.exists()).toBe(true)         // 元素存在
expect(wrapper.text()).toBe('內容')         // 文字內容
expect(wrapper.html()).toContain('<div>')   // HTML 內容
expect(wrapper.classes()).toContain('active') // CSS 類別
expect(wrapper.attributes('href')).toBe('/') // 屬性值

// 函數斷言
expect(fn).toHaveBeenCalled()               // 被調用
expect(fn).toHaveBeenCalledTimes(1)         // 被調用次數
expect(fn).toHaveBeenCalledWith('arg')      // 被調用時的參數
```

## 🎨 測試最佳實踐

### AAA 模式

每個測試都應該遵循 AAA 模式：

```typescript
it('測試描述', () => {
  // Arrange（準備）: 設置測試數據和環境
  const data = { name: 'Test' }
  const wrapper = mount(Component, { props: data })

  // Act（執行）: 執行要測試的操作
  wrapper.find('button').trigger('click')

  // Assert（斷言）: 驗證結果是否符合預期
  expect(wrapper.emitted('click')).toBeTruthy()
})
```

### 測試命名

使用清晰、描述性的測試名稱：

```typescript
// ✅ 好的命名
it('應該在點擊按鈕時發出 submit 事件')
it('應該在 email 格式錯誤時顯示錯誤訊息')

// ❌ 不好的命名
it('測試按鈕')
it('測試 1')
```

### 單一職責

每個測試應該只測試一件事：

```typescript
// ✅ 好的做法 - 分開測試
it('應該顯示 title prop', () => {
  // 只測試 title
})

it('應該顯示 description prop', () => {
  // 只測試 description
})

// ❌ 不好的做法 - 測試太多東西
it('應該顯示 title 和 description 並且有正確的樣式還要響應點擊', () => {
  // 測試太多東西，難以維護
})
```

### 測試獨立性

測試之間不應該互相依賴：

```typescript
// ✅ 好的做法 - 每個測試獨立
describe('Counter', () => {
  it('初始值應該為 0', () => {
    const wrapper = mount(Counter)
    expect(wrapper.vm.count).toBe(0)
  })

  it('點擊後應該加 1', () => {
    const wrapper = mount(Counter)  // 重新創建
    wrapper.find('button').trigger('click')
    expect(wrapper.vm.count).toBe(1)
  })
})
```

### 測試可見行為，而非實作細節

```typescript
// ✅ 好的做法 - 測試用戶可見的行為
it('應該顯示用戶名稱', () => {
  const wrapper = mount(UserProfile, {
    props: { user: { name: '張三' } }
  })
  expect(wrapper.text()).toContain('張三')
})

// ❌ 不好的做法 - 測試內部實作
it('data 應該有 internalState 屬性', () => {
  const wrapper = mount(Component)
  expect(wrapper.vm.internalState).toBeDefined()
})
```

## 📊 測試覆蓋率

### 查看覆蓋率報告

```bash
pnpm test:coverage
```

執行後會生成：
- **終端輸出**: 簡要的覆蓋率摘要
- **HTML 報告**: `coverage/index.html`（在瀏覽器中打開查看詳細報告）

### 覆蓋率門檻

當前設定的門檻（在 `vitest.config.ts` 中）：

```typescript
thresholds: {
  lines: 60,      // 行覆蓋率至少 60%
  functions: 60,  // 函數覆蓋率至少 60%
  branches: 50,   // 分支覆蓋率至少 50%
  statements: 60, // 語句覆蓋率至少 60%
}
```

建議隨著專案成熟逐步提高門檻。

## 🔧 進階技巧

### 使用 beforeEach 和 afterEach

當多個測試需要相同的設置時：

```typescript
describe('MyComponent', () => {
  let wrapper

  // 每個測試前執行
  beforeEach(() => {
    wrapper = mount(MyComponent, {
      props: { title: '測試' }
    })
  })

  // 每個測試後執行（清理）
  afterEach(() => {
    wrapper.unmount()
  })

  it('測試 1', () => {
    // wrapper 已經準備好了
  })

  it('測試 2', () => {
    // 每個測試都有全新的 wrapper
  })
})
```

### Mock 外部依賴

```typescript
import { vi } from 'vitest'

// Mock 模組
vi.mock('~/utils/api', () => ({
  fetchData: vi.fn(() => Promise.resolve({ data: 'mocked' }))
}))

// Mock 函數
const mockFn = vi.fn()
mockFn('arg1', 'arg2')
expect(mockFn).toHaveBeenCalledWith('arg1', 'arg2')
```

### 測試非同步代碼

```typescript
it('應該載入資料', async () => {
  const wrapper = mount(AsyncComponent)

  // 等待 Promise 完成
  await wrapper.vm.$nextTick()

  // 或使用 flushPromises
  await flushPromises()

  expect(wrapper.text()).toContain('資料已載入')
})
```

### 快照測試

快照測試會保存組件的輸出，未來的測試會與快照比較：

```typescript
it('應該與快照匹配', () => {
  const wrapper = mount(Component)
  expect(wrapper.html()).toMatchSnapshot()
})
```

第一次執行時會創建快照，之後的執行會比對。如果輸出改變：
- 如果是預期的改變：按 `u` 更新快照
- 如果是意外的改變：修復代碼

## 🐛 常見問題

### Q: 測試中找不到組件

**A**: 確保使用正確的路徑別名：

```typescript
// ✅ 使用 ~ 或 @ 別名
import MyComponent from '~/components/MyComponent.vue'

// ❌ 相對路徑可能會有問題
import MyComponent from '../../components/MyComponent.vue'
```

### Q: 測試時組件樣式沒有應用

**A**: Vitest 預設不處理 CSS。如果需要測試樣式相關的功能，使用 E2E 測試（Playwright）。

### Q: Cannot find module 錯誤

**A**: 確保 `vitest.config.ts` 正確配置了路徑別名。

### Q: Suspense 警告

**A**: 這是 Nuxt 的正常行為，不影響測試。可以忽略。

## 📚 學習資源

- [Vitest 官方文檔](https://vitest.dev/)
- [Vue Test Utils 官方文檔](https://test-utils.vuejs.org/)
- [Nuxt Testing 文檔](https://nuxt.com/docs/getting-started/testing)
- [測試最佳實踐](https://github.com/goldbergyoni/javascript-testing-best-practices)





