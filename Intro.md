# 專案介紹與技術棧

## Onelink 是什麼？

Onelink 是一個「App 連結整理工具」。想像你有很多常用的 App 連結想分享給朋友，或是在換新手機時想快速還原所有書籤——Onelink 讓你把這些連結整理在一個頁面，產生一個分享連結，對方點開就能看到你的 App 清單。

**最大特色：不需要帳號、不需要後端伺服器。** 所有資料都藏在網址裡。

---

## 你會學到什麼？

讀完這份文件，你將能夠：

1. 從空白專案建立一個 Nuxt 3 應用程式
2. 理解 Vue 3 Composition API 的核心概念
3. 用 Tailwind CSS 快速排版
4. 實作「無後端」的資料儲存架構
5. 撰寫 Vitest 單元測試
6. 部署到 Vercel
7. 用技術語言清楚說明這個專案

---

## 技術棧一覽

| 技術 | 用途 | 為什麼選它 |
|------|------|----------|
| **Nuxt 3** | 前端框架 | Vue 3 的最佳實踐框架，自動處理路由、import、SSR |
| **Vue 3** | UI 元件 | Composition API 讓邏輯更清晰可重用 |
| **Tailwind CSS** | 樣式 | 不用寫 CSS 檔案，直接在 HTML 上寫 class |
| **VueDraggable** | 拖曳排序 | 讓使用者可以拖曳連結改變順序 |
| **Headless UI** | 無樣式元件 | 提供鍵盤可操作、無障礙的 UI 行為 |
| **VueUse** | 工具函式庫 | 常用的 Composable 集合 |
| **js-base64** | 資料編解碼 | 把資料轉成 Base64 存進 URL |
| **Vitest** | 測試框架 | 快速、與 Vite 整合良好的測試工具 |
| **Vercel** | 部署平台 | 免費、一鍵部署 |

---

## 專案目錄結構

```
apps-onelink/
├── pages/
│   └── index.vue          # 唯一的頁面（主頁）
├── components/
│   ├── AppForm/           # 左側表單元件
│   │   ├── Profile.vue    # 名稱、分類輸入
│   │   ├── Links.vue      # 連結列表（可拖曳）
│   │   ├── SocialLinks.vue# App 圖示列表
│   │   ├── Preview.vue    # 手機預覽框
│   │   └── Hr.vue         # 分隔線
│   ├── Base/
│   │   └── FormSection.vue# 通用表單區塊佈局
│   └── Templates/
│       └── Simple.vue     # 手機預覽的實際內容
├── composables/
│   ├── useAppData.ts      # 資料存取邏輯
│   └── data/
│       └── appCategories.ts # 靜態示範資料 + TypeScript 型別
├── tests/
│   └── unit/
│       └── useAppData.test.ts # 單元測試
├── nuxt.config.ts         # Nuxt 設定
└── tailwind.config.ts     # Tailwind 設定
```

---

## 畫面架構

```
┌─────────────────────────────────────┬──────────────┐
│           左側：編輯區（2/3 寬）         │ 右側：預覽（1/3）│
│                                     │              │
│  [Profile 區塊]                      │  ┌────────┐  │
│  名稱輸入 / 分類輸入                   │  │手機模擬 │  │
│                                     │  │        │  │
│  [App 圖示區塊]                       │  │ 預覽   │  │
│  拖曳排序的 App 連結                   │  │ 畫面   │  │
│                                     │  │        │  │
│  [Links 區塊]                        │  └────────┘  │
│  自訂連結（Label + URL）               │              │
│                                     │              │
│  [底部示範按鈕]                        │              │
│  AI / Language / Crypto / ...       │              │
└─────────────────────────────────────┴──────────────┘
```

---

## 重點問答

**Q1：介紹一下你做的這個專案。**

> 這是一個 App 連結整理工具，讓使用者可以把常用 App 連結集中在一個頁面並分享。技術上使用 Nuxt 3 作為框架，Vue 3 Composition API 開發元件，最大特點是不需要後端伺服器，所有資料透過 Base64 編碼存在 URL 中。

**Q2：為什麼選擇 Nuxt 而不是純 Vue CLI 專案？**

> Nuxt 提供了很多開箱即用的功能：自動路由（根據 pages 目錄自動產生路由）、自動 import（composables 和 components 不需要手動 import）、以及 SSR/SSG 支援。這些功能讓開發更有效率，也符合業界最佳實踐。
>
> SSR（Server-Side Rendering）是指每次使用者請求時，由伺服器動態產生 HTML 再回傳，好處是首屏載入快、對 SEO 友善。SSG（Static Site Generation）則是在 build 時就預先產生所有 HTML 靜態檔案，部署後不需要伺服器運算，速度更快、成本更低。Nuxt 用 `nuxt build` 啟用 SSR、`nuxt generate` 啟用 SSG，切換非常方便。這個專案目前用 SSG 部署到 Vercel，因為內容不需要即時從伺服器取得。

**Q3：專案的技術選型是如何決定的？**

> 每個套件都有明確的職責：Tailwind 負責樣式、VueDraggable 負責拖曳互動、Headless UI 提供無障礙的元件行為、Vitest 負責測試。選擇這些套件是因為它們都是目前社群最主流、文件最完整的選擇。
