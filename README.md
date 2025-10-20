<div align="center">
  <br />
  <a href="#" target="_blank">
    <img src="./public/assets/images/dashboard.png" alt="專案橫幅" />
  </a>
  © Open Dev Society。本專案採用 AGPL-3.0 授權；如果您修改、重新發布或部署本專案（包括作為網路服務），您必須在相同授權下釋出您的原始碼並標註 OpenStock。
  <br />
  <br/>

  <div>
    <img src="https://img.shields.io/badge/-Next.js-black?style=for-the-badge&logoColor=white&logo=next.js&color=000000" alt="Next.js badge" />
    <img src="https://img.shields.io/badge/-TypeScript-black?style=for-the-badge&logoColor=white&logo=typescript&color=3178C6"/>
    <img src="https://img.shields.io/badge/-Tailwind%20CSS-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=38B2AC"/>
    <img src="https://img.shields.io/badge/-shadcn/ui-black?style=for-the-badge&logoColor=white&logo=shadcnui&color=000000"/>
    <img src="https://img.shields.io/badge/-Radix%20UI-black?style=for-the-badge&logoColor=white&logo=radixui&color=000000"/>
    <img src="https://img.shields.io/badge/-Better%20Auth-black?style=for-the-badge&logoColor=white&logo=betterauth&color=000000"/>
    <img src="https://img.shields.io/badge/-MongoDB-black?style=for-the-badge&logoColor=white&logo=mongodb&color=00A35C"/>
    <img src="https://img.shields.io/badge/-Inngest-black?style=for-the-badge&logoColor=white&logo=inngest&color=000000"/>
    <img src="https://img.shields.io/badge/-Nodemailer-black?style=for-the-badge&logoColor=white&logo=gmail&color=EA4335"/>
    <img src="https://img.shields.io/badge/-TradingView-black?style=for-the-badge&logoColor=white&logo=tradingview&color=2962FF"/>
    <img src="https://img.shields.io/badge/-Finnhub-black?style=for-the-badge&logoColor=white&color=30B27A"/>
    <img src="https://img.shields.io/badge/-CodeRabbit-black?style=for-the-badge&logoColor=white&logo=coderabbit&color=9146FF"/>
  </div>
</div>

# OpenStock

OpenStock 是昂貴市場平台的開源替代方案。追蹤即時價格、設定個人化提醒，並探索詳細的公司資訊——開放建構，為每個人而設，永久免費。

注意：OpenStock 是由社群建立，並非經紀商。根據資料提供商規則和您的配置，市場資料可能會有延遲。此處內容不構成財務建議。

## 📋 目錄

1. ✨ [簡介](#introduction)
2. 🌍 [Open Dev Society 宣言](#manifesto)
3. ⚙️ [技術堆疊](#tech-stack)
4. 🔋 [功能特色](#features)
5. 🤸 [快速開始](#quick-start)
6. 🔐 [環境變數](#environment-variables)
7. 🧱 [專案結構](#project-structure)
8. 📡 [資料與整合](#data--integrations)
9. 🧪 [腳本與工具](#scripts--tooling)
10. 🤝 [貢獻](#contributing)
11. 🛡️ [安全性](#security)
12. 📜 [授權](#license)
13. 🙏 [致謝](#acknowledgements)

## ✨ 簡介

OpenStock 是一個現代化的股票市場應用程式，採用 Next.js（App Router）、shadcn/ui 和 Tailwind CSS、Better Auth 進行身份驗證、MongoDB 用於資料持久化、Finnhub 提供市場資料、TradingView 小工具提供豐富的圖表功能，以及 Inngest 處理可靠的背景任務。它專為專業人士設計且對學生友善——無付費牆，無任何限制。

## 🌍 Open Dev Society 宣言 <a name="manifesto"></a>

我們生活在一個知識被隱藏在付費牆後的世界。工具被鎖在訂閱制中。資訊被偏見扭曲。新手被告知他們「不夠好」而無法貢獻。

我們相信有更好的方式。

- 我們的信念：技術應該屬於每個人。知識應該是開放、免費且可及的。社群應該以信任歡迎新手，而非設立門檻。
- 我們的使命：建構真正有影響力的免費開源專案：
    - 專業人士和學生都能無障礙使用的工具。
    - 學習永久免費的知識平台。
    - 引導而非評判每位初學者的社群。
    - 建立在信任而非利潤之上的資源。
- 我們的承諾：我們永遠不會鎖定知識。我們永遠不會收取存取費用。我們永遠不會以信任換取金錢。我們依靠透明度、捐款和社群的力量運作。
- 我們的呼籲：如果您曾經感到不被接納、難以找到免費資源，或想要建構有意義的事物——您屬於這裡。

因為未來屬於那些公開建構它的人。

## ⚙️ 技術堆疊

核心技術
- Next.js 15（App Router）、React 19
- TypeScript
- Tailwind CSS v4（透過 @tailwindcss/postcss）
- shadcn/ui + Radix UI 元件
- Lucide 圖示

身份驗證與資料
- Better Auth（電子郵件/密碼）搭配 MongoDB 適配器
- MongoDB + Mongoose
- Finnhub API 提供股票代碼、公司資料和市場新聞
- TradingView 嵌入式小工具

自動化與通訊
- Inngest（事件、定時任務、透過 Gemini 的 AI 推理）
- Nodemailer（Gmail 傳輸）
- next-themes、cmdk（命令面板）、react-hook-form

程式語言組成
- TypeScript（~93.4%）、CSS（~6%）、JavaScript（~0.6%）

## 🔋 功能特色

- 身份驗證
    - 使用 Better Auth + MongoDB 適配器的電子郵件/密碼驗證
    - 透過 Next.js 中介軟體強制保護路由
- 全域搜尋和 Command + K 面板
    - 由 Finnhub 支援的快速股票搜尋
    - 閒置時顯示熱門股票；防抖查詢
- 自選股清單
    - 每位使用者的自選股清單儲存在 MongoDB（每位使用者的股票代碼唯一）
- 股票詳情
    - TradingView 股票資訊、K線圖/進階圖表、基準線、技術分析
    - 公司簡介和財務小工具
- 市場總覽
    - 熱力圖、報價和熱門新聞（TradingView 小工具）
- 個人化入門指引
    - 收集國家、投資目標、風險承受度、偏好產業
- 電子郵件與自動化
    - AI 個人化歡迎郵件（透過 Inngest 使用 Gemini）
    - 每日新聞摘要郵件（定時任務）根據使用者自選股個人化
- 精緻的使用者介面
    - shadcn/ui 元件、Radix 元件、Tailwind v4 設計代幣
    - 預設深色主題
- 鍵盤快捷鍵
    - Cmd/Ctrl + K 快速操作/搜尋

## 🤸 快速開始

前置需求
- Node.js 20+ 和 pnpm 或 npm
- MongoDB 連接字串
- Finnhub API 金鑰（支援免費方案；即時資料可能需要付費）
- 用於電子郵件的 Gmail 帳號（或更新 Nodemailer 傳輸設定）
- 選用：Google Gemini API 金鑰（用於 AI 生成的歡迎介紹）

複製並安裝
```bash
git clone https://github.com/Open-Dev-Society/OpenStock.git
cd OpenStock

# 選擇一個：
pnpm install
# 或
npm install
```

配置環境
- 建立 `.env` 檔案（請參閱[環境變數](#environment-variables)）
- 驗證資料庫連線：
```bash
pnpm test:db
# 或
npm run test:db
```

執行開發環境
```bash
# Next.js 開發環境（Turbopack）
pnpm dev
# 或
npm run dev
```

本地執行 Inngest（工作流程、定時任務、AI）
```bash
npx inngest-cli@latest dev
```

建置與啟動（正式環境）
```bash
pnpm build && pnpm start
# 或
npm run build && npm start
```

開啟 http://localhost:3000 檢視應用程式。

## 🔐 環境變數

在專案根目錄建立 `.env` 檔案：

```env
# 核心設定
NODE_ENV=development

# 資料庫
MONGODB_URI=mongodb+srv://<user>:<pass>@<cluster>/<db>?retryWrites=true&w=majority

# Better Auth
BETTER_AUTH_SECRET=your_better_auth_secret
BETTER_AUTH_URL=http://localhost:3000

# Finnhub
FINNHUB_API_KEY=your_finnhub_key
# 選用：客戶端公開變數（如果客戶端程式碼需要）
NEXT_PUBLIC_FINNHUB_API_KEY=
FINNHUB_BASE_URL=https://finnhub.io/api/v1

# Inngest AI（Gemini）
GEMINI_API_KEY=your_gemini_api_key

# 電子郵件（透過 Gmail 的 Nodemailer；若啟用 2FA 請考慮使用應用程式密碼）
NODEMAILER_EMAIL=youraddress@gmail.com
NODEMAILER_PASSWORD=your_gmail_app_password
```

注意事項
- 盡可能將私鑰保留在伺服器端。
- 如果使用 `NEXT_PUBLIC_` 變數，請記住它們會暴露給瀏覽器。
- 在正式環境中，建議使用專用的 SMTP 提供商，而非個人 Gmail。

## 🧱 專案結構

```
app/
  (auth)/
    layout.tsx
    sign-in/page.tsx
    sign-up/page.tsx
  (root)/
    layout.tsx
    page.tsx
    help/page.tsx
    stocks/[symbol]/page.tsx
  api/inngest/route.ts
  globals.css
  layout.tsx
components/
  ui/…          # shadcn/radix 元件（button、dialog、command、input 等）
  forms/…       # InputField、SelectField、CountrySelectField、FooterLink
  Header.tsx、Footer.tsx、SearchCommand.tsx、WatchlistButton.tsx、…
database/
  models/watchlist.model.ts
  mongoose.ts
lib/
  actions/…     # 伺服器操作（auth、finnhub、user、watchlist）
  better-auth/…
  inngest/…     # client、functions、prompts
  nodemailer/…  # transporter、電子郵件模板
  constants.ts、utils.ts
scripts/
  test-db.mjs
types/
  global.d.ts
next.config.ts          # i.ibb.co 圖片網域白名單
postcss.config.mjs      # Tailwind v4 postcss 設定
components.json         # shadcn 配置
public/assets/images/   # 標誌和截圖
```

## 📡 資料與整合

- Finnhub
    - 股票搜尋、公司簡介和市場新聞。
    - 設定 `FINNHUB_API_KEY` 和 `FINNHUB_BASE_URL`（預設：https://finnhub.io/api/v1）。
    - 免費方案可能返回延遲報價；請遵守速率限制和條款。

- TradingView
    - 用於圖表、熱力圖、報價和時間線的嵌入式小工具。
    - `i.ibb.co` 的外部圖片已在 `next.config.ts` 中列入白名單。

- Better Auth + MongoDB
    - 使用 MongoDB 適配器的電子郵件/密碼驗證。
    - 透過中介軟體驗證工作階段；大多數路由受保護，公開例外包括 `sign-in`、`sign-up`、資源和 Next 內部路徑。

- Inngest
    - 工作流程：
        - `app/user.created` → AI 個人化歡迎郵件
        - 定時任務 `0 12 * * *` → 每位使用者的每日新聞摘要
    - 本地開發：`npx inngest-cli@latest dev`。

- 電子郵件（Nodemailer）
    - Gmail 傳輸。更新憑證或切換到您的 SMTP 提供商。
    - 歡迎郵件和新聞摘要郵件的模板。

## 🧪 腳本與工具

套件腳本
- `dev`：使用 Turbopack 的 Next.js 開發伺服器
- `build`：正式環境建置（Turbopack）
- `start`：執行正式環境伺服器
- `lint`：ESLint
- `test:db`：驗證資料庫連線

開發體驗
- TypeScript 嚴格模式
- Tailwind CSS v4（無需單獨的 tailwind.config）
- 使用 Radix 元件的 shadcn/ui 元件
- cmdk 命令面板、next-themes、lucide-react 圖示


## 🤝 貢獻

您屬於這裡。無論您是學生、自學開發者或資深工程師——我們都歡迎貢獻。

- 開啟 issue 討論想法和錯誤
- 尋找「good first issue」或「help wanted」
- 保持 PR 專注；UI 變更請附上截圖
- 保持友善、引導初學者、不設門檻——這就是 ODS 的方式

## 🛡️ 安全性

如果您發現安全漏洞：
- 請勿開啟公開 issue
- 電子郵件：opendevsociety@gmail.com
- 我們將協調負責任的揭露並迅速修補

## 📜 授權

OpenStock 現在及未來都將保持免費且對所有人開放。正式的開源授權將新增到此儲存庫；在此之前，我們接受基於開放和透明承諾的貢獻。

## 🙏 致謝

- Finnhub 提供可及的市場資料
- TradingView 提供可嵌入的市場小工具
- shadcn/ui、Radix UI、Tailwind CSS、Next.js 社群
- Inngest 提供可靠的背景任務和工作流程
- Better Auth 提供簡單且安全的身份驗證
- 所有讓開放工具成為可能的貢獻者

— 公開建構，為每個人，永久免費。Open Dev Society。

> © Open Dev Society。本專案採用 AGPL-3.0 授權；如果您修改、重新發布或部署本專案（包括作為網路服務），您必須在相同授權下釋出您的原始碼並標註 OpenStock。


## 我們的榮譽貢獻者
- [ravixalgorithm](https://github.com/ravixalgorithm)
- [Priyanshuu00007](https://github.com/Priyanshuu00007)
- [chinnsenn](https://github.com/chinnsenn)

## 特別感謝
特別感謝 [Adrian Hajdin (JavaScript Mastery)](https://github.com/adrianhajdin)——他優秀的股票市場應用程式教學對於在 Open Dev Society 下為開源社群建構 OpenStock 起到了關鍵作用。如果您覺得這個專案有幫助，請查看他的頻道並為他精彩的內容按讚！

GitHub：[adrianhajdin](https://github.com/adrianhajdin)
YouTube 教學：[Stock Market App Tutorial](https://www.youtube.com/watch?v=gu4pafNCXng)
YouTube 頻道：[JavaScript Mastery](https://www.youtube.com/@javascriptmastery)
