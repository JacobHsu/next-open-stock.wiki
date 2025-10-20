# 每日新聞功能 - 完整指南

## 📋 目錄
1. [快速開始](#快速開始)
2. [環境配置](#環境配置)
3. [測試功能](#測試功能)
4. [部署上線](#部署上線)
5. [常見問題](#常見問題)

---

## 🚀 快速開始

### 前置需求
- ✅ Gmail 帳號（用於發送郵件）
- ✅ Google Gemini API 金鑰（免費）

### 三步驟設定

#### 1. 取得 API 金鑰

**Gemini API（免費）：**
- 訪問：https://aistudio.google.com/app/apikey
- 點擊「Create API key」
- 複製金鑰

**Gmail 應用程式密碼：**
- 訪問：https://myaccount.google.com/apppasswords
- 輸入應用程式名稱：`OpenStock`
- 複製 16 位數密碼（移除空格）

#### 2. 配置 `.env`

`.env` 檔案已經設定好，確認以下內容正確：

```env
# Gemini AI
GEMINI_API_KEY=您的_Gemini_API_金鑰

# Email
NODEMAILER_EMAIL=您的Gmail@gmail.com
NODEMAILER_PASSWORD=16位數應用程式密碼（無空格）

# 固定收件人模式（不需要資料庫）
FIXED_NEWS_RECIPIENT=收件人Email@gmail.com
FIXED_NEWS_RECIPIENT_NAME=收件人名字

# 固定股票清單（逗號分隔）
FIXED_NEWS_SYMBOLS=AAPL,TSLA,GOOGL,MSFT,NVDA
```

#### 3. 啟動測試

開啟兩個終端：

```bash
# 終端 1 - 應用程式
npm run dev

# 終端 2 - Inngest
npx inngest-cli@latest dev
```

測試發送：
```
http://localhost:3000/api/test-news
```

---

## 🔧 環境配置

### 固定收件人模式（推薦）

**優點**：
- ✅ 不需要資料庫
- ✅ 不需要註冊帳號
- ✅ 直接配置即用

**配置方法**：

在 `.env` 設定：
```env
FIXED_NEWS_RECIPIENT=您的Email
FIXED_NEWS_RECIPIENT_NAME=您的名字
FIXED_NEWS_SYMBOLS=AAPL,TSLA,GOOGL,MSFT,NVDA
```

### 資料庫模式

**使用時機**：多使用者，需要管理自選股

**配置方法**：

註解掉固定模式：
```env
# FIXED_NEWS_RECIPIENT=...
# FIXED_NEWS_RECIPIENT_NAME=...
```

啟用 Better Auth：
```env
BETTER_AUTH_SECRET=您的密鑰
BETTER_AUTH_URL=http://localhost:3000
```

---

## 🧪 測試功能

### 測試端點

| 端點 | 用途 | 說明 |
|------|------|------|
| `/api/test-news` | 觸發完整流程 | 測試新聞摘要郵件 |

### 檢查清單

**本地測試：**
- [ ] 兩個終端都在運行
- [ ] `http://localhost:3000` 可訪問
- [ ] `http://localhost:8288` (Inngest) 可訪問
- [ ] 訪問 `/api/test-news` 收到新聞郵件

**終端訊息：**
```
✅ 成功的標誌：
📧 使用固定收件人模式: your-email@gmail.com
📊 使用固定股票清單: [ 'AAPL', 'TSLA', ... ]
✅ 郵件發送成功！
```

---

## 🌐 部署上線

### 步驟 1：註冊服務（都是免費）

**Inngest Cloud：**
- 訪問：https://www.inngest.com/
- 註冊並建立專案
- 取得 `INNGEST_EVENT_KEY` 和 `INNGEST_SIGNING_KEY`

**Vercel：**
- 訪問：https://vercel.com/
- 用 GitHub 登入

### 步驟 2：推送到 GitHub

```bash
git add .
git commit -m "feat: 每日新聞功能"
git push
```

### 步驟 3：部署到 Vercel

1. Vercel Dashboard → Import Project
2. 選擇您的 GitHub 儲存庫
3. 添加環境變數：

```env
# 複製本地 .env 的所有內容，加上：
INNGEST_EVENT_KEY=從_Inngest_取得
INNGEST_SIGNING_KEY=從_Inngest_取得
```

4. Deploy

### 步驟 4：連接 Inngest

1. Inngest Dashboard → Apps → Sync App
2. 輸入 URL：`https://您的網域.vercel.app/api/inngest`
3. 點擊 Sync

### 驗證部署

- [ ] Inngest Dashboard → Functions → 看到 `daily-news-summary`
- [ ] 測試：`https://您的網域.vercel.app/api/test-news`
- [ ] 收到測試郵件
- [ ] 等待每天 UTC 12:00 (台灣時間 20:00) 自動發送

---

## ⏰ 修改發送時間

編輯 `lib/inngest/functions.ts` 第 11 行：

```typescript
// 台灣時間對照表
{ cron: '0 0 * * *' }   // 早上 08:00
{ cron: '0 4 * * *' }   // 中午 12:00
{ cron: '0 10 * * *' }  // 下午 18:00
{ cron: '0 12 * * *' }  // 晚上 20:00 ← 目前
```

---

## 🎨 自訂股票清單

編輯 `.env`：

```env
# 科技股
FIXED_NEWS_SYMBOLS=AAPL,MSFT,GOOGL,META,AMZN

# 電動車
FIXED_NEWS_SYMBOLS=TSLA,RIVN,LCID,NIO

# AI 晶片
FIXED_NEWS_SYMBOLS=NVDA,AMD,INTC,QCOM

# 台灣科技 ADR
FIXED_NEWS_SYMBOLS=TSM,UMC,ASX

# 不指定（使用一般市場新聞）
# FIXED_NEWS_SYMBOLS=
```

---

## ❓ 常見問題

### Q1: 沒收到郵件？

**分層測試：**

1. **測試 Gmail 配置：**
   ```
   http://localhost:3000/api/test-email?to=您的Email
   ```

   ❌ 如果失敗顯示「Invalid login」：
   - 檢查是否使用應用程式密碼（不是一般密碼）
   - 密碼是否為 16 位數無空格
   - 重新產生應用程式密碼

2. **檢查 Inngest：**
   - 訪問 http://localhost:8288
   - 查看 Functions 是否有 `daily-news-summary`
   - 查看 Runs 的執行記錄

3. **查看終端日誌：**
   - 終端 1 (npm run dev) 是否有錯誤
   - 尋找紅色錯誤訊息

### Q2: Gemini API 錯誤

**檢查：**
- API key 是否正確
- 是否超過免費額度（每天 1,500 次）
- 重新產生 API key：https://aistudio.google.com/app/apikey

### Q3: 部署後沒自動發送

**檢查：**
- Inngest Dashboard → Apps → 確認已同步
- Inngest Dashboard → Functions → 狀態為 Active
- Vercel 環境變數是否都設定正確
- 在 Inngest Dashboard 手動觸發測試

### Q4: 應用程式密碼是什麼？

Gmail 啟用兩步驟驗證後，第三方應用程式不能用一般密碼，需要產生專用的 16 位數「應用程式密碼」。

**如何取得：**
1. 訪問：https://myaccount.google.com/apppasswords
2. 輸入名稱：`OpenStock`
3. 複製 16 位數密碼
4. **移除所有空格**後貼到 `.env`

---

## 📊 費用說明

| 服務 | 免費額度 | 每月成本 |
|------|---------|---------|
| Vercel | Hobby 方案 | $0 |
| Inngest | 10,000 次執行 | $0 |
| Gemini API | 每天 1,500 請求 | $0 |
| Gmail | 應用程式密碼 | $0 |
| **總計** | - | **$0** |

每日新聞每月只執行約 30 次，**完全免費**！

---

## 🎯 完整流程總結

### 本地測試
```
1. 取得 API 金鑰 (Gemini + Gmail)
2. 配置 .env
3. 啟動服務 (npm run dev + inngest dev)
4. 測試發送 (/api/test-news)
5. 收到郵件 ✓
```

### 部署上線
```
1. 註冊 Inngest Cloud
2. 推送到 GitHub
3. 部署到 Vercel
4. 添加環境變數 (包含 Inngest keys)
5. 連接 Inngest
6. 自動運行 ✓
```

### 監控管理
```
1. Inngest Dashboard - 查看執行狀態
2. Vercel Logs - 查看伺服器日誌
3. Gmail - 每天收到新聞 ✓
```

---

## 📞 需要協助？

如果遇到問題，請提供：

1. 哪個端點出問題（test-email / test-news）
2. 完整的錯誤訊息或 JSON 回應
3. Inngest Dashboard 的截圖（如果相關）
4. 終端的錯誤訊息

這樣才能快速找出問題！

---

## 🎉 完成！

設定完成後，您將擁有：

- ✅ 每天自動收到個人化市場新聞
- ✅ AI 生成的易讀摘要
- ✅ 追蹤您關注的股票
- ✅ 完全免費的服務
- ✅ 專業的監控和日誌

享受您的自動化新聞服務！📰✨
