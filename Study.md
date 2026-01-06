### 為什麼選擇 Next.js 15 的 App Router 而不是 Pages Router？

<details>
<summary>查看</summary>

#### 選擇 App Router 的原因：

1. **更好的效能表現**
   - Server Components 預設啟用，減少客戶端 JavaScript bundle 大小
   - 串流渲染（Streaming）讓頁面可以漸進式載入
   - 自動程式碼分割更細緻

2. **更直觀的路由結構**
   - 基於檔案系統的路由更符合直覺
   - Layout、Loading、Error 等特殊檔案讓關注點分離更清晰
   - 平行路由和攔截路由提供更靈活的 UI 模式

3. **資料獲取的改進**
   - Server Actions 讓表單提交和資料變更更簡單
   - 原生支援 `async/await` 在 Server Components
   - 不需要 `getServerSideProps` 或 `getStaticProps`


#### React Server Components (RSC)

更好的效能表現：從 Client-Side 到 Server-First  
在 Page Router 中，所有的元件預設都是 Client Components，這意味著瀏覽器需要下載並執行大量的 JavaScript。  
在 App Router中， 預設所有元件都是 Server Components。它們在伺服器上渲染，只將生成的 HTML 和極少量的資料發送到客戶端。這大幅減少了 JavaScript Bundle 的體積。  

#### 串流渲染 (Streaming)

App Router 支援透過 loading.js 或是 React <Suspense> 實現串流。伺服器可以先傳送頁面的骨架（Skeleton），等資料準備好後再「推播」剩下的內容，使用者不需要等待整個頁面 API 都抓完才能看到畫面。  

### 路由段（Route Segments）的獨立分割

Page Router 是以「頁面」為最小分割單位。如果你有 10 個頁面共用一個側邊欄（Sidebar），切換頁面時，雖然側邊欄不會重新渲染，但分割的顆粒度仍停留在整個 Page。
App Router 的優勢： 它是基於 Layout 階層 進行分割的。 layout.js、page.js、甚至嵌套的 template.js 都是獨立的小塊。


特性 | Page Router | App Router
-- | -- | --
最小分割單位 | 頁面 (Page) | 路由段 (Segment) / 組件
JS 內容 | 包含 Server 端的渲染邏輯 | 僅包含 Client Component 互動邏輯
切換成本 | 需加載完整的新頁面 JS | 僅加載該層級所需的 JS
Bundle 大小 | 隨著頁面複雜度線性增加 | 顯著減小，因多數代碼留在 Server


#### Server Actions 

是 Next.js App Router 中最具革命性的功能之一。簡單來說，它讓你能夠在 React 組件中直接定義並呼叫執行在伺服器上的異步函數。

在過去，如果你要處理表單提交，你需要建立一個 API Route (/api/user)，然後在前端使用 fetch 或 axios 發送請求。有了 Server Actions，這一切變得像呼叫普通函數一樣簡單。


雖然 Server Actions 看起來寫在前端代碼附近，但它們在執行時會變成一個 POST 請求。

'use server' 指令： 這是啟動關鍵。你必須在函數頂部或檔案頂部標註這行字，Next.js 才會知道這段程式碼必須在伺服器端執行，且永遠不會被打包到客戶端的 JavaScript 中。

安全性： 因為程式碼留在伺服器，你可以在 Server Action 中直接寫數據庫查詢（如 Prisma、Mongoose）或使用私密的 API Key，而不用擔心洩露給瀏覽器。

</details>

---


### 在這個項目中利用了 App Router 的哪些特性？

<details>
<summary>查看</summary>

#### 在 OpenStock 中使用的 App Router 特性：

```typescript
// 1. 路由群組 (Route Groups)
app/
  (auth)/          // 認證相關頁面群組
    layout.tsx     // 共用的認證 layout
    sign-in/
    sign-up/
  (root)/          // 主要應用程式群組
    layout.tsx     // 主應用的 layout
    stocks/
    watchlist/

// 2. 動態路由與平行載入
app/(root)/stocks/[symbol]/page.tsx  // 動態股票代碼

// 3. Server Actions
lib/actions/
  finnhub.actions.ts   // 伺服器端的 API 呼叫
  watchlist.actions.ts // 資料庫操作

// 4. Metadata API
app/layout.tsx
export const metadata = {
  title: 'OpenStock',
  description: '開源股票市場平台'
}
```

#### 具體優勢：

- **減少 70% 的客戶端 JavaScript**：大部分組件都是 Server Components
- **更快的初始載入**：使用 Streaming 讓 TradingView widgets 不阻塞頁面渲染
- **簡化的資料流**：Server Actions 讓 watchlist 的 CRUD 操作不需要建立 API routes

</details>

---

### 項目使用了 Tailwind CSS v4，和 v3 遇到了什麼遷移問題？

<details>
<summary>查看</summary>

#### Tailwind CSS v4 的主要變更：

1. **不再需要 `tailwind.config.js`**
   ```css
   /* 改用 CSS 變數配置 */
   @import "tailwindcss";

   @theme {
     --color-brand: #3b82f6;
     --font-family-display: 'Inter', sans-serif;
   }
   ```

2. **原生 CSS 層疊層（Cascade Layers）**
   ```css
   @layer theme, base, components, utilities;
   ```

3. **更快的編譯速度**
   - 使用 Lightning CSS 引擎
   - 比 v3 快約 5-10 倍

#### 在 OpenStock 中的配置：

```javascript
// postcss.config.mjs
export default {
  plugins: {
    '@tailwindcss/postcss': {} // v4 的 PostCSS 插件
  }
}
```

```json
// package.json
{
  "devDependencies": {
    "@tailwindcss/postcss": "^4",
    "tailwindcss": "^4"
  }
}
```

#### 遷移中遇到的問題：

1. **shadcn/ui 相容性**
   - shadcn 的某些組件仍依賴 v3 的配置方式
   - 解決方案：手動調整 `components.json`

2. **自訂顏色配置**
   ```css
   /* v3: tailwind.config.js */
   theme: {
     extend: {
       colors: {
         brand: '#3b82f6'
       }
     }
   }

   /* v4: globals.css */
   @theme {
     --color-brand: #3b82f6;
   }
   ```

3. **插件生態系統**
   - 部分第三方插件尚未支援 v4
   - 例如：`tw-animate-css` 需要特殊處理

#### 為什麼選擇 v4？

   - 配合 Turbopack 使用，開發體驗絲般順滑
   - 生產構建時間減少約 40%
   - 擁抱 CSS 原生特性（變數、層疊層）
   - 更好的 IDE 支援和型別提示

</details>


## 性能優化

### 在 `SearchCommand.tsx:45` 中實現了防抖（debounce）

<details>
<summary>查看</summary>

#### 防抖（Debounce）vs 節流（Throttle）

```typescript
// 當前實作：防抖
const debouncedSearch = useDebounce(handleSearch, 300);

useEffect(() => {
  debouncedSearch();
}, [searchTerm]);
```

#### 防抖的工作原理：

```
用戶輸入: A -> AP -> APP -> APPL -> APPLE
時間軸:    0ms  50ms  100ms  150ms  200ms  500ms
                                           ↓
                                        執行搜尋 "APPLE"
```

**特點**：只在用戶「停止輸入」後執行，避免頻繁 API 呼叫

#### 節流的工作原理：

```
用戶輸入: A -> AP -> APP -> APPL -> APPLE
時間軸:    0ms  50ms  100ms  150ms  200ms
          ↓           ↓              ↓
        搜尋 "A"   搜尋 "APP"    搜尋 "APPLE"
```

**特點**：固定時間間隔執行，保證一定頻率的更新

#### 為什麼選擇 300ms？

1. **用戶體驗的平衡點**
   ```
   100ms - 太短，用戶打字速度慢時會觸發多次
   300ms - 大部分用戶的打字間隔
   500ms - 太長，感覺遲鈍
   ```

2. **實驗數據**
   - Google 搜尋：使用 150-200ms
   - 股票代碼通常 3-5 個字元，300ms 剛好

3. **API 成本考量**
   - Finnhub 免費層有 60 calls/minute 限制
   - 防抖能有效減少不必要的請求

#### 如果改用節流會怎樣？

```typescript
// 假設改成節流
const throttledSearch = useThrottle(handleSearch, 300);

// 問題：
// 1. 用戶輸入 "AAPL" (4個字元，200ms)
//    - 只會搜尋 "A"，因為還沒到 300ms
// 2. 用戶快速輸入會漏掉最終結果
// 3. 產生更多無用的 API 請求
```

#### 實際測試：

| 輸入方式 | 防抖（300ms） | 節流（300ms） |
|---------|--------------|--------------|
| 快速輸入 "AAPL" | 1 次 API 請求 | 2-3 次請求 |
| 逐字輸入 "APPLE" | 1 次 API 請求 | 5 次請求 |
| 貼上 "TSLA" | 1 次 API 請求 | 1 次請求 |

**結論**：對於搜尋場景，防抖是最佳選擇。

</details>

---

### `useTradingViewWidget.tsx:8-9` 中用了 `dataset.loaded` 來防止重複加載

<details>
<summary>查看</summary>

#### 問題場景：

```typescript
useEffect(() => {
  if (!containerRef.current) return;
  if (containerRef.current.dataset.loaded) return; // 🎯 關鍵檢查

  // 載入 TradingView 腳本...
}, [scriptUrl, config, height])
```

#### 解決的問題：

**問題 1：React Strict Mode 的雙重渲染**

```typescript
// React 18 Strict Mode 會執行兩次 useEffect
<StrictMode>
  <App />
</StrictMode>

// 沒有 dataset.loaded 的話：
// 第一次執行：載入腳本 ✓
// 第二次執行：又載入一次腳本 ✗ (重複！)
```

**問題 2：快速路由切換**

```typescript
// 使用者快速切換股票
/stocks/AAPL → /stocks/TSLA → /stocks/AAPL

// 如果 AAPL 頁面的 cleanup 還沒完成，
// 第二次進入會重複載入
```

**問題 3：TradingView 腳本的副作用**

```typescript
// TradingView 腳本會：
// 1. 在全域註冊事件監聽器
// 2. 建立 WebSocket 連接
// 3. 設定定時器

// 重複載入會造成：
// - 記憶體洩漏
// - 多個 WebSocket 連接
// - 圖表資料重複請求
```

#### 當前實作的優缺點：

**優點：**
- ✅ 簡單有效
- ✅ 利用 DOM API，不額外佔用記憶體
- ✅ 可以在 DevTools 中直接檢視

**缺點：**
- ❌ 依賴 DOM 狀態，不是純 React 方式
- ❌ 如果 ref 被替換，`dataset` 會丟失
- ❌ TypeScript 型別不夠嚴謹

#### 其他解決方案：

**方案 1：使用 useRef 標記**

```typescript
const useTradingViewWidget = (scriptUrl: string, config: object, height = 600) => {
  const containerRef = useRef<HTMLDivElement>(null);
  const isLoadedRef = useRef(false); // 🎯 用 ref 追蹤

  useEffect(() => {
    if (!containerRef.current || isLoadedRef.current) return;

    // 載入腳本...
    isLoadedRef.current = true;

    return () => {
      isLoadedRef.current = false;
    };
  }, [scriptUrl, config, height]);

  return containerRef;
};
```

**優點**：純 React 方式，型別安全
**缺點**：需要額外的 ref

**方案 2：使用 useEffectOnce（只執行一次）**

```typescript
import { useEffectOnce } from 'react-use';

const useTradingViewWidget = (scriptUrl: string, config: object, height = 600) => {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffectOnce(() => {
    if (!containerRef.current) return;

    const script = document.createElement("script");
    script.src = scriptUrl;
    script.async = true;
    script.innerHTML = JSON.stringify(config);
    containerRef.current.appendChild(script);

    return () => {
      containerRef.current?.removeChild(script);
    };
  });

  return containerRef;
};
```

**優點**：語意清晰
**缺點**：config 變更時不會重新載入

**方案 3：使用唯一 key（最佳方案）**

```typescript
// TradingViewWidget.tsx
const TradingViewWidget = ({ scriptUrl, config, height }: Props) => {
  const widgetKey = useMemo(
    () => `${scriptUrl}-${JSON.stringify(config)}`,
    [scriptUrl, config]
  );

  return (
    <div key={widgetKey}> {/* 🎯 key 變更時強制重新掛載 */}
      <WidgetContent scriptUrl={scriptUrl} config={config} height={height} />
    </div>
  );
};

// WidgetContent - 簡化的 hook，不需要防重複邏輯
const useTradingViewWidget = (scriptUrl: string, config: object, height = 600) => {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!containerRef.current) return;

    // 直接載入，不需要檢查
    const script = document.createElement("script");
    script.src = scriptUrl;
    script.async = true;
    script.innerHTML = JSON.stringify(config);
    containerRef.current.appendChild(script);

    return () => {
      if (containerRef.current) {
        containerRef.current.innerHTML = '';
      }
    };
  }, []); // 空依賴，因為 key 變更會重新掛載

  return containerRef;
};
```

**優點**：
- ✅ 最符合 React 哲學
- ✅ 自動處理 config 變更
- ✅ 不需要額外的防重複邏輯

</details>

---



