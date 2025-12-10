# Watchlist 功能實作技術文件

## 📋 目錄
1. [架構概述](#架構概述)
2. [MongoDB 本地端設定](#mongodb-本地端設定)
3. [資料儲存方式](#資料儲存方式)
4. [完整實作流程](#完整實作流程)
5. [API 說明](#api-說明)
6. [使用範例](#使用範例)
7. [常見問題](#常見問題)

---

## 架構概述

### 🏗️ 雙重儲存架構

OpenStock 的 Watchlist 採用**混合式儲存架構**，同時使用前端和後端儲存：

```
┌─────────────────────────────────────────────────────────┐
│                    前端 (Client-side)                    │
│  ┌──────────────────────────────────────────────────┐  │
│  │          localStorage (瀏覽器本地儲存)              │  │
│  │  - 即時性高、速度快                                  │  │
│  │  - 不需要登入即可使用                                │  │
│  │  - 限單一使用者、單一瀏覽器                          │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                           ↕
┌─────────────────────────────────────────────────────────┐
│                    後端 (Server-side)                    │
│  ┌──────────────────────────────────────────────────┐  │
│  │          MongoDB (雲端/本地資料庫)                  │  │
│  │  - 支援多裝置同步                                    │  │
│  │  - 用於每日新聞摘要功能                              │  │
│  │  - 需要使用者登入                                    │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 📊 設計原因

| 儲存方式 | 使用情境 | 優點 | 限制 |
|---------|---------|------|------|
| **localStorage** | 前端即時互動、快速查詢 | 無需 API 請求、即時響應 | 僅限單一瀏覽器 |
| **MongoDB** | 每日新聞摘要、跨裝置同步 | 持久化儲存、支援多用戶 | 需要網路連線 |

---

## MongoDB 本地端設定

### 方法一：MongoDB Community Edition（本機安裝）

#### Windows
```bash
# 1. 下載 MongoDB Community Server
# 前往 https://www.mongodb.com/try/download/community
# 選擇 Windows 版本下載

# 2. 安裝完成後，啟動 MongoDB
# MongoDB 預設會安裝為 Windows 服務，自動啟動

# 3. 驗證安裝
mongosh
# 應該會連線到 mongodb://localhost:27017
```

#### macOS
```bash
# 使用 Homebrew 安裝
brew tap mongodb/brew
brew install mongodb-community@7.0

# 啟動 MongoDB 服務
brew services start mongodb-community@7.0

# 驗證安裝
mongosh
```

#### Linux (Ubuntu/Debian)
```bash
# 1. 匯入 MongoDB GPG 金鑰
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor

# 2. 新增 MongoDB 套件源
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | \
sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

# 3. 安裝 MongoDB
sudo apt-get update
sudo apt-get install -y mongodb-org

# 4. 啟動服務
sudo systemctl start mongod
sudo systemctl enable mongod

# 5. 驗證安裝
mongosh
```

### 方法二：Docker（推薦用於開發）

```bash
# 1. 使用 Docker 執行 MongoDB
docker run -d \
  --name mongodb-openstock \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password123 \
  -v mongodb_data:/data/db \
  mongo:7.0

# 2. 連線測試
docker exec -it mongodb-openstock mongosh -u admin -p password123
```

### 方法三：MongoDB Atlas（免費雲端版）

```bash
# 1. 前往 https://www.mongodb.com/cloud/atlas/register
# 2. 註冊免費帳號
# 3. 建立免費 Cluster (M0 Free Tier - 512MB)
# 4. 設定 Database User 和 IP Whitelist (0.0.0.0/0 允許所有)
# 5. 獲取連線字串，類似：
#    mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/
```

### 環境變數設定

在 `.env` 檔案中設定 MongoDB 連線字串：

```env
# === 本地端 MongoDB ===
MONGODB_URI=mongodb://localhost:27017/openstock

# === Docker MongoDB (有帳密) ===
MONGODB_URI=mongodb://admin:password123@localhost:27017/openstock?authSource=admin

# === MongoDB Atlas (雲端) ===
MONGODB_URI=mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/openstock?retryWrites=true&w=majority
```

### 測試資料庫連線

```bash
# 執行測試腳本
pnpm test:db
# 或
npm run test:db

# 應該會看到：
# ✅ MongoDB Connected mongodb://localhost:27017/openstock in development
```

---

## 資料儲存方式

### 1. 前端儲存 (localStorage)

#### 資料結構 (`lib/watchlist.ts`)

```typescript
interface WatchlistItem {
    symbol: string;      // 股票代碼（大寫）
    company: string;     // 公司名稱
    addedAt: number;     // 加入時間戳（毫秒）
}

// 儲存格式
localStorage['stock-watchlist'] = JSON.stringify([
    {
        symbol: "AAPL",
        company: "Apple Inc.",
        addedAt: 1704067200000
    },
    {
        symbol: "MSFT",
        company: "Microsoft Corporation",
        addedAt: 1704153600000
    }
]);
```

#### 核心函數

**檔案位置**: `lib/watchlist.ts`

```typescript
// 1. 獲取所有自選股
export const getWatchlist = (): WatchlistItem[] => {
    if (typeof window === 'undefined') return [];

    try {
        const data = localStorage.getItem('stock-watchlist');
        return data ? JSON.parse(data) : [];
    } catch (error) {
        console.error('Error reading watchlist:', error);
        return [];
    }
};

// 2. 檢查股票是否在自選股中
export const isInWatchlist = (symbol: string): boolean => {
    const watchlist = getWatchlist();
    return watchlist.some(item =>
        item.symbol.toUpperCase() === symbol.toUpperCase()
    );
};

// 3. 加入自選股
export const addToWatchlist = (symbol: string, company: string): boolean => {
    if (typeof window === 'undefined') return false;

    try {
        const watchlist = getWatchlist();
        const symbolUpper = symbol.toUpperCase();

        // 檢查是否已存在
        if (watchlist.some(item => item.symbol === symbolUpper)) {
            return false;
        }

        const newItem: WatchlistItem = {
            symbol: symbolUpper,
            company,
            addedAt: Date.now(),
        };

        watchlist.push(newItem);
        localStorage.setItem('stock-watchlist', JSON.stringify(watchlist));
        return true;
    } catch (error) {
        console.error('Error adding to watchlist:', error);
        return false;
    }
};

// 4. 移除自選股
export const removeFromWatchlist = (symbol: string): boolean => {
    if (typeof window === 'undefined') return false;

    try {
        const watchlist = getWatchlist();
        const symbolUpper = symbol.toUpperCase();
        const filtered = watchlist.filter(item => item.symbol !== symbolUpper);

        if (filtered.length === watchlist.length) {
            return false; // 股票不存在
        }

        localStorage.setItem('stock-watchlist', JSON.stringify(filtered));
        return true;
    } catch (error) {
        console.error('Error removing from watchlist:', error);
        return false;
    }
};

// 5. 清空自選股
export const clearWatchlist = (): void => {
    if (typeof window === 'undefined') return;

    try {
        localStorage.removeItem('stock-watchlist');
    } catch (error) {
        console.error('Error clearing watchlist:', error);
    }
};
```

### 2. 後端儲存 (MongoDB)

#### 資料庫 Schema (`database/models/watchlist.model.ts`)

```typescript
import { Schema, model, models, type Document, type Model } from 'mongoose';

export interface WatchlistItem extends Document {
    userId: string;      // 使用者 ID
    symbol: string;      // 股票代碼
    company: string;     // 公司名稱
    addedAt: Date;       // 加入時間
}

const WatchlistSchema = new Schema<WatchlistItem>(
    {
        userId: {
            type: String,
            required: true,
            index: true  // 索引，加速查詢
        },
        symbol: {
            type: String,
            required: true,
            uppercase: true,  // 自動轉大寫
            trim: true        // 去除空白
        },
        company: {
            type: String,
            required: true,
            trim: true
        },
        addedAt: {
            type: Date,
            default: Date.now
        },
    },
    { timestamps: false }
);

// 複合唯一索引：防止同一使用者重複加入相同股票
WatchlistSchema.index({ userId: 1, symbol: 1 }, { unique: true });

export const Watchlist: Model<WatchlistItem> =
    (models?.Watchlist as Model<WatchlistItem>) ||
    model<WatchlistItem>('Watchlist', WatchlistSchema);
```

#### MongoDB Collection 結構

```javascript
// Collection: watchlist
{
    "_id": ObjectId("659a1b2c3d4e5f6a7b8c9d0e"),
    "userId": "user_abc123",
    "symbol": "AAPL",
    "company": "Apple Inc.",
    "addedAt": ISODate("2024-01-07T12:00:00.000Z")
}
```

#### Server Actions (`lib/actions/watchlist.actions.ts`)

```typescript
'use server';

import { connectToDatabase } from '@/database/mongoose';
import { Watchlist } from '@/database/models/watchlist.model';

/**
 * 根據使用者 email 獲取自選股代碼列表
 * 用於：每日新聞摘要功能
 */
export async function getWatchlistSymbolsByEmail(
    email: string
): Promise<string[]> {
    if (!email) return [];

    try {
        const mongoose = await connectToDatabase();
        const db = mongoose.connection.db;
        if (!db) throw new Error('MongoDB connection not found');

        // Better Auth 將使用者儲存在 "user" collection
        const user = await db.collection('user').findOne<{
            _id?: unknown;
            id?: string;
            email?: string;
        }>({ email });

        if (!user) return [];

        const userId = (user.id as string) || String(user._id || '');
        if (!userId) return [];

        // 查詢該使用者的所有自選股，只回傳 symbol 欄位
        const items = await Watchlist.find(
            { userId },
            { symbol: 1 }
        ).lean();

        return items.map((i) => String(i.symbol));
    } catch (err) {
        console.error('getWatchlistSymbolsByEmail error:', err);
        return [];
    }
}
```

---

## 完整實作流程

### 1. React Hook (`hooks/useWatchlist.ts`)

提供給組件使用的自選股 Hook：

```typescript
'use client';

import { useState, useEffect, useCallback } from 'react';
import {
    getWatchlist,
    isInWatchlist as checkIsInWatchlist,
    addToWatchlist as addSymbol,
    removeFromWatchlist as removeSymbol,
    WatchlistItem
} from '@/lib/watchlist';

export const useWatchlist = () => {
    const [watchlist, setWatchlist] = useState<WatchlistItem[]>([]);
    const [isLoading, setIsLoading] = useState(true);

    // 在組件掛載時載入自選股
    useEffect(() => {
        const loadWatchlist = () => {
            const items = getWatchlist();
            setWatchlist(items);
            setIsLoading(false);
        };

        loadWatchlist();

        // 監聽其他分頁的 localStorage 變更（跨分頁同步）
        const handleStorageChange = (e: StorageEvent) => {
            if (e.key === 'stock-watchlist') {
                loadWatchlist();
            }
        };

        window.addEventListener('storage', handleStorageChange);
        return () => window.removeEventListener('storage', handleStorageChange);
    }, []);

    const isInWatchlist = useCallback((symbol: string): boolean => {
        return checkIsInWatchlist(symbol);
    }, []);

    const addToWatchlist = useCallback((symbol: string, company: string) => {
        const success = addSymbol(symbol, company);
        if (success) {
            setWatchlist(getWatchlist());
        }
        return success;
    }, []);

    const removeFromWatchlist = useCallback((symbol: string) => {
        const success = removeSymbol(symbol);
        if (success) {
            setWatchlist(getWatchlist());
        }
        return success;
    }, []);

    return {
        watchlist,
        isLoading,
        isInWatchlist,
        addToWatchlist,
        removeFromWatchlist,
    };
};

// 針對單一股票的 Hook
export const useWatchlistStatus = (symbol: string) => {
    const [isInList, setIsInList] = useState(false);
    const [isLoading, setIsLoading] = useState(true);

    useEffect(() => {
        const checkStatus = () => {
            const status = checkIsInWatchlist(symbol);
            setIsInList(status);
            setIsLoading(false);
        };

        checkStatus();

        // 監聽 storage 變更
        const handleStorageChange = (e: StorageEvent) => {
            if (e.key === 'stock-watchlist') {
                checkStatus();
            }
        };

        window.addEventListener('storage', handleStorageChange);
        return () => window.removeEventListener('storage', handleStorageChange);
    }, [symbol]);

    const toggle = useCallback((company: string) => {
        if (isInList) {
            const success = removeSymbol(symbol);
            if (success) setIsInList(false);
            return !isInList;
        } else {
            const success = addSymbol(symbol, company);
            if (success) setIsInList(true);
            return !isInList;
        }
    }, [symbol, isInList]);

    return {
        isInWatchlist: isInList,
        isLoading,
        toggle,
    };
};
```

### 2. UI 組件 (`components/WatchlistButton.tsx`)

自選股按鈕組件：

```typescript
"use client";
import React, { useMemo, useEffect } from "react";
import { useWatchlistStatus } from "@/hooks/useWatchlist";

const WatchlistButton = ({
    symbol,
    company,
    isInWatchlist: initialIsInWatchlist,
    showTrashIcon = false,
    type = "button",
    onWatchlistChange,
}: WatchlistButtonProps) => {
    const { isInWatchlist, isLoading, toggle } = useWatchlistStatus(symbol);

    const label = useMemo(() => {
        if (type === "icon") return isInWatchlist ? "" : "";
        return isInWatchlist ? "Remove from Watchlist" : "Add to Watchlist";
    }, [isInWatchlist, type]);

    const handleClick = () => {
        const newStatus = toggle(company);
        onWatchlistChange?.(symbol, newStatus);
    };

    // 與父組件同步狀態
    useEffect(() => {
        if (!isLoading &&
            initialIsInWatchlist !== undefined &&
            initialIsInWatchlist !== isInWatchlist) {
            onWatchlistChange?.(symbol, isInWatchlist);
        }
    }, [isInWatchlist, isLoading, initialIsInWatchlist, symbol, onWatchlistChange]);

    if (isLoading) {
        return (
            <button disabled className="watchlist-btn opacity-50 cursor-not-allowed">
                Loading...
            </button>
        );
    }

    // Icon 模式：顯示星星圖示
    if (type === "icon") {
        return (
            <button
                title={isInWatchlist ? `Remove ${symbol} from watchlist` : `Add ${symbol} to watchlist`}
                aria-label={isInWatchlist ? `Remove ${symbol} from watchlist` : `Add ${symbol} to watchlist`}
                className={`watchlist-icon-btn ${isInWatchlist ? "watchlist-icon-added" : ""}`}
                onClick={handleClick}
            >
                <svg
                    xmlns="http://www.w3.org/2000/svg"
                    viewBox="0 0 24 24"
                    fill={isInWatchlist ? "#FACC15" : "none"}
                    stroke="#FACC15"
                    strokeWidth="1.5"
                    className="watchlist-star"
                >
                    <path
                        strokeLinecap="round"
                        strokeLinejoin="round"
                        d="M11.48 3.499a.562.562 0 011.04 0l2.125 5.111a.563.563 0 00.475.345l5.518.442c.499.04.701.663.321.988l-4.204 3.602a.563.563 0 00-.182.557l1.285 5.385a.562.562 0 01-.84.61l-4.725-2.885a.563.563 0 00-.586 0L6.982 20.54a.562.562 0 01-.84-.61l1.285-5.385a.563.563 0 00-.182-.557L3.04 10.385a.563.563 0 01.321-.988l5.518-.442a.563.563 0 00.475-.345l2.125-5.111z"
                    />
                </svg>
            </button>
        );
    }

    // Button 模式：顯示文字按鈕
    return (
        <button
            className={`watchlist-btn ${isInWatchlist ? "watchlist-remove" : ""}`}
            onClick={handleClick}
        >
            {showTrashIcon && isInWatchlist ? (
                <svg
                    xmlns="http://www.w3.org/2000/svg"
                    fill="none"
                    viewBox="0 0 24 24"
                    strokeWidth={1.5}
                    stroke="currentColor"
                    className="w-5 h-5 mr-2"
                >
                    <path strokeLinecap="round" strokeLinejoin="round" d="M6 7h12M9 7V5a1 1 0 011-1h4a1 1 0 011 1v2m-7 4v6m4-6v6m4-6v6" />
                </svg>
            ) : null}
            <span>{label}</span>
        </button>
    );
};

export default WatchlistButton;
```

### 3. 自選股頁面 (`app/(root)/watchlist/page.tsx`)

顯示使用者所有自選股的頁面：

```typescript
'use client';

import React from 'react';
import Link from 'next/link';
import { useWatchlist } from '@/hooks/useWatchlist';

const WatchlistPage = () => {
    const { watchlist, isLoading, removeFromWatchlist } = useWatchlist();

    const handleRemove = (symbol: string) => {
        if (confirm(`Remove ${symbol} from watchlist?`)) {
            removeFromWatchlist(symbol);
        }
    };

    if (isLoading) {
        return (
            <div className="flex min-h-screen items-center justify-center">
                <div className="text-gray-400 text-xl">Loading watchlist...</div>
            </div>
        );
    }

    if (watchlist.length === 0) {
        return (
            <div className="flex min-h-screen items-center justify-center p-4">
                <div className="text-center">
                    <h2 className="text-2xl font-bold text-gray-300 mb-2">
                        Your Watchlist is Empty
                    </h2>
                    <p className="text-gray-500 mb-6">
                        Start adding stocks to your watchlist to track them here.
                    </p>
                    <Link
                        href="/"
                        className="inline-block px-6 py-3 bg-teal-600 hover:bg-teal-700 text-white rounded-lg transition-colors"
                    >
                        Browse Stocks
                    </Link>
                </div>
            </div>
        );
    }

    return (
        <div className="min-h-screen p-4 md:p-6 lg:p-8">
            <div className="max-w-7xl mx-auto">
                <div className="mb-6">
                    <h1 className="text-3xl font-bold text-gray-100 mb-2">
                        My Watchlist
                    </h1>
                    <p className="text-gray-400">
                        {watchlist.length} {watchlist.length === 1 ? 'stock' : 'stocks'} in your watchlist
                    </p>
                </div>

                <div className="bg-gray-900 rounded-lg shadow-xl overflow-hidden">
                    <div className="overflow-x-auto">
                        <table className="w-full">
                            <thead className="bg-gray-800 border-b border-gray-700">
                                <tr>
                                    <th className="px-6 py-4 text-left text-sm font-semibold text-gray-300">
                                        Symbol
                                    </th>
                                    <th className="px-6 py-4 text-left text-sm font-semibold text-gray-300">
                                        Company
                                    </th>
                                    <th className="px-6 py-4 text-left text-sm font-semibold text-gray-300">
                                        Added
                                    </th>
                                    <th className="px-6 py-4 text-right text-sm font-semibold text-gray-300">
                                        Actions
                                    </th>
                                </tr>
                            </thead>
                            <tbody className="divide-y divide-gray-800">
                                {watchlist.map((item) => (
                                    <tr
                                        key={item.symbol}
                                        className="hover:bg-gray-800 transition-colors"
                                    >
                                        <td className="px-6 py-4">
                                            <Link
                                                href={`/stocks/${item.symbol}`}
                                                className="text-teal-400 hover:text-teal-300 font-semibold text-lg"
                                            >
                                                {item.symbol}
                                            </Link>
                                        </td>
                                        <td className="px-6 py-4 text-gray-300">
                                            {item.company}
                                        </td>
                                        <td className="px-6 py-4 text-gray-400 text-sm">
                                            {new Date(item.addedAt).toLocaleDateString()}
                                        </td>
                                        <td className="px-6 py-4 text-right">
                                            <button
                                                onClick={() => handleRemove(item.symbol)}
                                                className="px-4 py-2 bg-red-600 hover:bg-red-700 text-white rounded-lg transition-colors text-sm font-medium"
                                            >
                                                Remove
                                            </button>
                                        </td>
                                    </tr>
                                ))}
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    );
};

export default WatchlistPage;
```

### 4. 每日新聞摘要整合 (`lib/inngest/functions.ts`)

使用 MongoDB 中的自選股資料發送每日新聞：

```typescript
import { inngest } from "@/lib/inngest/client";
import { NEWS_SUMMARY_EMAIL_PROMPT } from "@/lib/inngest/prompts";
import { sendNewsSummaryEmail } from "@/lib/nodemailer";
import { getAllUsersForNewsEmail } from "@/lib/actions/user.actions";
import { getWatchlistSymbolsByEmail } from "@/lib/actions/watchlist.actions";
import { getNews } from "@/lib/actions/finnhub.actions";
import { getFormattedTodayDate } from "@/lib/utils";

export const sendDailyNewsSummary = inngest.createFunction(
    { id: 'daily-news-summary' },
    [
        { event: 'app/send.daily.news' },  // 手動觸發
        { cron: '0 12 * * *' }             // 每天中午 12:00
    ],
    async ({ step }) => {
        // Step 1: 獲取所有使用者
        const fixedRecipient = process.env.FIXED_NEWS_RECIPIENT;

        let users: User[] = [];

        if (fixedRecipient) {
            // 固定收件人模式（用於測試）
            console.log('📧 使用固定收件人模式:', fixedRecipient);
            users = [{
                id: 'fixed-recipient',
                email: fixedRecipient,
                name: process.env.FIXED_NEWS_RECIPIENT_NAME || 'User'
            }];
        } else {
            // 資料庫模式（正式環境）
            console.log('📧 從資料庫讀取使用者...');
            users = await step.run('get-all-users', getAllUsersForNewsEmail);
        }

        if (!users || users.length === 0) {
            return { success: false, message: 'No users found for news email' };
        }

        // Step 2: 為每位使用者抓取新聞
        const results = await step.run('fetch-user-news', async () => {
            const perUser: Array<{ user: User; articles: MarketNewsArticle[] }> = [];
            const fixedSymbols = process.env.FIXED_NEWS_SYMBOLS;

            for (const user of users as User[]) {
                try {
                    let symbols: string[] = [];

                    if (fixedSymbols) {
                        // 固定股票清單模式
                        symbols = fixedSymbols.split(',')
                            .map(s => s.trim())
                            .filter(s => s.length > 0);
                        console.log('📊 使用固定股票清單:', symbols);
                    } else {
                        // 🔥 從 MongoDB 讀取使用者的自選股
                        symbols = await getWatchlistSymbolsByEmail(user.email);
                        console.log('📊 從資料庫讀取自選股:', symbols);
                    }

                    let articles = await getNews(symbols);
                    articles = (articles || []).slice(0, 6);  // 限制最多 6 篇

                    // 如果沒有新聞，使用一般市場新聞
                    if (!articles || articles.length === 0) {
                        console.log('⚠️ 沒有找到股票新聞，使用一般市場新聞');
                        articles = await getNews();
                        articles = (articles || []).slice(0, 6);
                    }

                    perUser.push({ user, articles });
                } catch (e) {
                    console.error('daily-news: error preparing user news', user.email, e);
                    perUser.push({ user, articles: [] });
                }
            }
            return perUser;
        });

        // Step 3: 使用 AI 生成新聞摘要
        const userNewsSummaries: { user: User; newsContent: string | null }[] = [];

        for (const { user, articles } of results) {
            try {
                const prompt = NEWS_SUMMARY_EMAIL_PROMPT.replace(
                    '{{newsData}}',
                    JSON.stringify(articles, null, 2)
                );

                const response = await step.ai.infer(`summarize-news-${user.email}`, {
                    model: step.ai.models.gemini({ model: 'gemini-2.5-flash-lite' }),
                    body: {
                        contents: [{ role: 'user', parts: [{ text: prompt }] }]
                    }
                });

                const part = response.candidates?.[0]?.content?.parts?.[0];
                const newsContent = (part && 'text' in part ? part.text : null) || 'No market news.';

                userNewsSummaries.push({ user, newsContent });
            } catch (e) {
                console.error('Failed to summarize news for:', user.email);
                userNewsSummaries.push({ user, newsContent: null });
            }
        }

        // Step 4: 寄送郵件
        await step.run('send-news-emails', async () => {
            await Promise.all(
                userNewsSummaries.map(async ({ user, newsContent }) => {
                    if (!newsContent) return false;

                    return await sendNewsSummaryEmail({
                        email: user.email,
                        date: getFormattedTodayDate(),
                        newsContent
                    });
                })
            );
        });

        return {
            success: true,
            message: 'Daily news summary emails sent successfully'
        };
    }
);
```

---

## API 說明

### 前端 API (localStorage)

| 函數 | 參數 | 回傳值 | 說明 |
|------|------|--------|------|
| `getWatchlist()` | - | `WatchlistItem[]` | 獲取所有自選股 |
| `isInWatchlist(symbol)` | `symbol: string` | `boolean` | 檢查股票是否在自選股中 |
| `addToWatchlist(symbol, company)` | `symbol: string`<br>`company: string` | `boolean` | 加入自選股<br>成功回傳 `true` |
| `removeFromWatchlist(symbol)` | `symbol: string` | `boolean` | 移除自選股<br>成功回傳 `true` |
| `clearWatchlist()` | - | `void` | 清空所有自選股 |

### 後端 API (MongoDB)

| Server Action | 參數 | 回傳值 | 說明 |
|--------------|------|--------|------|
| `getWatchlistSymbolsByEmail(email)` | `email: string` | `Promise<string[]>` | 根據使用者 email 獲取自選股代碼列表 |

### React Hooks

| Hook | 回傳值 | 說明 |
|------|--------|------|
| `useWatchlist()` | `{ watchlist, isLoading, isInWatchlist, addToWatchlist, removeFromWatchlist }` | 完整的自選股管理 Hook |
| `useWatchlistStatus(symbol)` | `{ isInWatchlist, isLoading, toggle }` | 針對單一股票的狀態管理 |

---

## 使用範例

### 範例 1: 在股票詳情頁加入自選股按鈕

```typescript
// app/(root)/stocks/[symbol]/page.tsx
import WatchlistButton from '@/components/WatchlistButton';

export default function StockPage({ params }: { params: { symbol: string } }) {
    const { symbol } = params;

    return (
        <div>
            <h1>{symbol}</h1>

            {/* Icon 模式：顯示星星圖示 */}
            <WatchlistButton
                symbol={symbol}
                company="Apple Inc."
                type="icon"
            />

            {/* Button 模式：顯示文字按鈕 */}
            <WatchlistButton
                symbol={symbol}
                company="Apple Inc."
                type="button"
            />
        </div>
    );
}
```

### 範例 2: 顯示使用者的自選股列表

```typescript
'use client';

import { useWatchlist } from '@/hooks/useWatchlist';

export default function MyWatchlist() {
    const { watchlist, isLoading, removeFromWatchlist } = useWatchlist();

    if (isLoading) return <div>Loading...</div>;

    return (
        <div>
            <h2>我的自選股 ({watchlist.length})</h2>
            <ul>
                {watchlist.map(item => (
                    <li key={item.symbol}>
                        {item.symbol} - {item.company}
                        <button onClick={() => removeFromWatchlist(item.symbol)}>
                            移除
                        </button>
                    </li>
                ))}
            </ul>
        </div>
    );
}
```

### 範例 3: 檢查股票是否在自選股中

```typescript
'use client';

import { useWatchlistStatus } from '@/hooks/useWatchlist';

export default function StockCard({ symbol }: { symbol: string }) {
    const { isInWatchlist, isLoading, toggle } = useWatchlistStatus(symbol);

    if (isLoading) return <div>Loading...</div>;

    return (
        <div>
            <h3>{symbol}</h3>
            <p>狀態: {isInWatchlist ? '已加入自選股' : '未加入'}</p>
            <button onClick={() => toggle('Company Name')}>
                {isInWatchlist ? '移除' : '加入'}
            </button>
        </div>
    );
}
```

### 範例 4: 手動觸發每日新聞摘要（測試用）

```typescript
// app/api/test-news/route.ts
import { inngest } from '@/lib/inngest/client';

export async function GET() {
    // 手動觸發每日新聞摘要事件
    await inngest.send({
        name: 'app/send.daily.news',
        data: {}
    });

    return Response.json({
        message: 'Daily news summary triggered successfully'
    });
}
```

---

## 常見問題

### Q1: localStorage 和 MongoDB 如何同步？

**A**: 目前的架構中，**兩者不會自動同步**。設計如下：

- **localStorage**: 用於前端即時互動，不需要登入
- **MongoDB**: 用於後端功能（如每日新聞摘要），需要登入

未來可以實作同步機制：
```typescript
// 使用者登入時，將 localStorage 的資料同步到 MongoDB
async function syncWatchlistToDatabase(userId: string) {
    const localWatchlist = getWatchlist();

    for (const item of localWatchlist) {
        await Watchlist.updateOne(
            { userId, symbol: item.symbol },
            {
                userId,
                symbol: item.symbol,
                company: item.company,
                addedAt: new Date(item.addedAt)
            },
            { upsert: true }  // 不存在則新增，存在則更新
        );
    }
}
```

### Q2: 為什麼不直接使用 MongoDB，而要用 localStorage？

**A**: 考量如下：

| 需求 | localStorage | MongoDB |
|------|-------------|---------|
| 即時響應 | ✅ 毫秒級 | ❌ 需要網路請求 |
| 無需登入 | ✅ 是 | ❌ 需要使用者登入 |
| 跨裝置同步 | ❌ 否 | ✅ 是 |
| 資料持久化 | ⚠️ 僅限瀏覽器 | ✅ 完全持久化 |
| 後端存取 | ❌ 不可 | ✅ 可以 |

**混合架構的優勢**：
- 提供良好的使用者體驗（快速響應）
- 支援後端功能（每日新聞）
- 允許未登入使用者也能使用自選股功能

### Q3: MongoDB 本地端和雲端版有什麼差異？

**A**:

| 項目 | 本地端 (Community) | 雲端 (Atlas) |
|------|-------------------|--------------|
| 費用 | 免費 | 免費 (M0 Tier 512MB) |
| 安裝 | 需要自行安裝 | 無需安裝 |
| 維護 | 自行維護 | 由 MongoDB 維護 |
| 效能 | 取決於本機硬體 | 穩定的雲端效能 |
| 備份 | 需自行設定 | 自動備份 |
| 適用情境 | 開發、測試 | 正式環境 |

**建議**：
- **開發階段**: Docker (最方便) 或 Community Edition
- **正式環境**: MongoDB Atlas (免費版已足夠小型專案)

### Q4: 如何檢視 MongoDB 中的資料？

**A**: 有以下幾種方式：

#### 1. 使用 MongoDB Compass (GUI 工具)
```bash
# 下載安裝 MongoDB Compass
# https://www.mongodb.com/products/compass

# 連線字串
mongodb://localhost:27017
```

#### 2. 使用 mongosh (命令列)
```bash
# 連線到 MongoDB
mongosh

# 切換到資料庫
use openstock

# 查看所有自選股
db.watchlist.find().pretty()

# 查詢特定使用者的自選股
db.watchlist.find({ userId: "user_abc123" })

# 統計自選股數量
db.watchlist.countDocuments()
```

#### 3. 在程式中查詢
```typescript
import { connectToDatabase } from '@/database/mongoose';
import { Watchlist } from '@/database/models/watchlist.model';

async function getAllWatchlists() {
    await connectToDatabase();
    const watchlists = await Watchlist.find({}).lean();
    console.log(watchlists);
}
```

### Q5: localStorage 會過期嗎？

**A**:
- localStorage 的資料**不會自動過期**
- 除非使用者手動清除瀏覽器資料，否則會永久保存
- 限制：每個網域約 5-10MB 儲存空間（瀏覽器而異）

### Q6: 如何在多個分頁間同步自選股？

**A**: 已在 `useWatchlist` Hook 中實作：

```typescript
// 監聽其他分頁的 localStorage 變更
useEffect(() => {
    const handleStorageChange = (e: StorageEvent) => {
        if (e.key === 'stock-watchlist') {
            loadWatchlist();  // 重新載入自選股
        }
    };

    window.addEventListener('storage', handleStorageChange);
    return () => window.removeEventListener('storage', handleStorageChange);
}, []);
```

**注意**: `storage` 事件**只會在不同分頁間觸發**，同一分頁內的變更不會觸發此事件。

### Q7: 如何測試每日新聞摘要功能？

**A**: 有兩種方式：

#### 方式 1: 使用 Inngest Dev Server
```bash
# 1. 啟動 Next.js
pnpm dev

# 2. 啟動 Inngest Dev Server (另一個終端機)
npx inngest-cli@latest dev

# 3. 前往 http://localhost:8288
# 4. 手動觸發 "daily-news-summary" 函數
```

#### 方式 2: 建立測試 API
```typescript
// app/api/test-news/route.ts
import { inngest } from '@/lib/inngest/client';

export async function GET() {
    await inngest.send({
        name: 'app/send.daily.news',
        data: {}
    });

    return Response.json({ message: 'News summary triggered' });
}

// 測試：訪問 http://localhost:3000/api/test-news
```

#### 方式 3: 使用固定收件人（推薦用於測試）
```env
# .env
FIXED_NEWS_RECIPIENT=your-email@gmail.com
FIXED_NEWS_RECIPIENT_NAME=Test User
FIXED_NEWS_SYMBOLS=AAPL,MSFT,GOOGL
```

這樣就不需要在 MongoDB 中建立使用者資料。

---

## 總結

### 🎯 核心架構

```
使用者互動
    ↓
localStorage (前端快速響應)
    ↓
React Hooks (useWatchlist)
    ↓
UI Components (WatchlistButton)

同時...

MongoDB (後端持久化)
    ↓
Server Actions (getWatchlistSymbolsByEmail)
    ↓
Inngest (每日新聞摘要 Cron)
    ↓
Email (Nodemailer)
```

### 🔑 關鍵檔案

| 檔案 | 功能 |
|------|------|
| `lib/watchlist.ts` | localStorage 操作 |
| `hooks/useWatchlist.ts` | React Hook |
| `components/WatchlistButton.tsx` | UI 組件 |
| `database/models/watchlist.model.ts` | MongoDB Schema |
| `lib/actions/watchlist.actions.ts` | Server Actions |
| `lib/inngest/functions.ts` | 每日新聞摘要 |

### 📚 延伸閱讀

- [MongoDB 官方文件](https://www.mongodb.com/docs/)
- [Mongoose ODM](https://mongoosejs.com/)
- [localStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [React Hooks 最佳實踐](https://react.dev/learn)


