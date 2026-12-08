<div align="center">

# 📈 Intelligent Real-Time Trading System

**An AI-powered, full-stack trading intelligence platform built for Indian equity markets (NSE / BSE).**

Real-time trading signals, client-side technical analysis, sentiment monitoring, macroeconomic tracking, portfolio management, and risk analytics — powered by **Google Gemini 2.5 Flash Lite**, **Next.js 15**, and an optional **Python FastAPI** ML engine.

<p>
  <img src="https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/PostgreSQL-NeonDB-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL via NeonDB" />
  <img src="https://img.shields.io/badge/Clerk-Auth-6C47FF?style=for-the-badge&logo=clerk&logoColor=white" alt="Clerk" />
  <img src="https://img.shields.io/badge/Gemini_2.5-Flash_Lite-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini AI" />
  <img src="https://img.shields.io/badge/FastAPI-Python-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
</p>

[✨ Features](#-key-features) •
[🏗️ Architecture](#️-system-architecture) •
[⚡ Quick Start](#-getting-started) •
[🔌 API Reference](#-api-reference) •
[🧠 Design Decisions](#-key-design-decisions) •
[📂 Structure](#-project-structure)

</div>

---

## 🎯 Overview

The **Intelligent Real-Time Trading System** brings institutional-style market analytics into a modern web dashboard tailored for **51 Indian equities (NIFTY 50 + select stocks)**. It combines deterministic IST-aware live market simulation, pure TypeScript technical indicators, Gemini-backed deep stock and macroeconomic analysis, and an optional Python FastAPI microservice for LSTM-style forecasting and reinforcement learning (RL)–inspired signals.

---

## ✨ Key Features

| Module | Highlights |
| :--- | :--- |
| 📊 **Live Market Dashboard** | 3-second polling across 51 NSE/BSE stocks with market overview, top movers, sentiment gauge, and portfolio summary. |
| 🤖 **AI Trading Signals** | Multi-factor `BUY` / `SELL` / `HOLD` signals scoring technicals, sentiment, and macro factors with targets and stop-loss levels. |
| 🕯️ **Interactive Charting & TA** | Candlestick charts (`Lightweight Charts`) with SMA20/SMA50 overlays, RSI, MACD, Bollinger Bands, and key support/resistance levels. |
| 📰 **Market Sentiment Tracker** | 0–100 sentiment gauge, Bullish/Neutral/Bearish distribution, 30-day trend chart, and scored stock-level news feeds. |
| 🏛️ **Indian Macro Intelligence** | Tracks 14 core Indian indicators (RBI Repo, CPI/WPI, GDP, India VIX, FII/DII flows) with Gemini sector-wise impact analysis. |
| 💼 **Portfolio & Watchlist** | Live P&L tracking, sector allocation donut charts, position averaging, and quick add/remove workflows. |
| 🛡️ **Risk & Position Sizing** | Beta, Sharpe, Sortino, Calmar, Max Drawdown, 95% VaR, concentration alerts, and a built-in 1:2 R:R position sizing calculator. |
| 💬 **Floating AI Assistant** | Context-aware Gemini chat drawer accessible from the sidebar for RSI, MACD, signal interpretation, and portfolio queries. |

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js 15 (App Router) |
| **Language** | TypeScript |
| **Styling & Typography** | Tailwind CSS, Poppins, Roboto Mono |
| **UI & Motion** | Radix UI, shadcn/ui (21 base components), Framer Motion, dnd-kit |
| **Data Visualisation** | Recharts, TradingView Lightweight Charts |
| **Authentication** | Clerk (`@clerk/nextjs`) |
| **Database & ORM** | PostgreSQL via NeonDB, Prisma |
| **Generative AI** | Google Gemini 2.5 Flash Lite (`@google/generative-ai`) |
| **Python ML Backend** *(Optional)* | FastAPI, Uvicorn, NumPy (LSTM-style & RL-inspired models) |

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    Client["🖥️ Browser (Next.js Client & Interactive Charts)"]

    subgraph NextJS["⚡ Next.js 15 App Router"]
        Public["/ Landing Page"]
        Auth["/(auth) Clerk Sign In & Sign Up"]
        Dash["/(dashboard) Protected Pages"]
        API["/api/* Route Handlers"]
    end

    subgraph External["☁️ Core Services"]
        Clerk["🔐 Clerk Auth Middleware"]
        Gemini["✨ Google Gemini 2.5 Flash Lite"]
        DB[("🐘 NeonDB PostgreSQL via Prisma")]
    end

    subgraph Python["🐍 Optional Python FastAPI Backend :8000"]
        PyTA["/api/technical-analysis"]
        PyPred["/api/predict (LSTM-style)"]
        PyRL["/api/rl-signal (RL-inspired)"]
        PySent["/api/sentiment (NLP)"]
    end

    Client --> NextJS
    NextJS --> Clerk
    API --> Gemini
    API --> DB
    API -.->|"Optional ML Offload"| Python
```

### 🔐 Authentication Flow
- Root layout (`app/layout.tsx`) wraps the application in `<ClerkProvider>`.
- `middleware.ts` protects all routes **except** public endpoints: `/`, `/sign-in`, `/sign-up`, and `/api/stocks`.
- All `/(dashboard)` routes enforce authentication via `auth.protect()`.
- Clerk's `UserButton` is integrated into the top header for profile management and sign-out.

---

## 🔄 Core Data Flows

### 📡 Trading Signal Generation

```mermaid
flowchart LR
    Visit["User opens /signals"] --> GetAPI["GET /api/signals"]
    GetAPI --> Cache{"Cache < 5 min?"}
    Cache -- "Yes (Hit)" --> Return["Return Cached Signals"]
    Cache -- "No (Miss)" --> Gen["generateMockSignals() for Top 20 Stocks"]
    Gen --> Hist["100-Day OHLCV + All TA Indicators"]
    Hist --> Score["Weighted Technical + Sentiment + Macro Scores"]
    Score --> Targets["Confidence (40–95%) + Target & Stop-Loss"]
    Targets --> Return
```

### 🧠 On-Demand AI Stock Analysis

```mermaid
flowchart LR
    Click["Click 'Analyse with AI' on /stocks/[symbol]"] --> PostAPI["POST /api/analysis"]
    PostAPI --> Local["Quote + 100-Day OHLCV + TA Indicators + Mock Headlines"]
    Local --> G1["Gemini: analyzeStockSentiment()"]
    Local --> G2["Gemini: generateTradingSignal()"]
    Local --> G3["Gemini: analyzeFullStock()"]
    G1 & G2 & G3 --> Merge["Combined Stock, TA, Sentiment, Signal & Full Report"]
```

---

## 📱 Application Pages & UI Shell

### 🧭 Persistent Layout Components
- **`sidebar.tsx`**: Fixed 224px desktop navigation (Dashboard, Stocks, Portfolio, Signals, Sentiment, Macro, Risk), live IST NSE countdown market status indicator (pulsing green when open, red when closed), and a floating **AI Assistant** chat drawer connected to `/api/chat`.
- **`header.tsx`**: Route-aware page title, instant stock search navigating to `/stocks/[SYMBOL]`, notification bell with 4 mock alerts and *"Mark all as read"*, Clerk `UserButton`, and mobile menu trigger.
- **`mobile-nav.tsx`**: Responsive sheet/drawer mirroring desktop navigation.

<details>
<summary><strong>📄 Expand Full Page-by-Page Breakdown (10 Pages)</strong></summary>

<br/>

1. **Landing Page (`/`)**: Public marketing showcase with typewriter hero (*"Ready to Trade Smarter?"*), `InfiniteMovingCards` live signal ticker, key stats (`10+ years`, `100k+ trades`, `100% uptime`, `100+ indicators`), 6 expandable feature cards, tech stack showcase, and Clerk-aware navigation CTAs.
2. **Authentication (`/sign-in`, `/sign-up`)**: Clerk hosted auth flows with automatic redirect to `/dashboard`.
3. **Main Dashboard (`/dashboard`)**: Polls `/api/stocks` and `/api/signals` every **3 seconds**; renders Market Overview, Top 5 AI Trading Signals, Sentiment Gauge, Top 5 Gainers/Losers, and Portfolio Summary with skeleton loaders.
4. **Stock Screener (`/stocks`)**: Live-polled (3s) sortable table of all 51 Indian stocks with symbol/name search, 15-sector filter, signal filter (`ALL` / `BUY` / `SELL` / `HOLD`), and signal total badges.
5. **Stock Detail (`/stocks/[symbol]`)**: Client-side TA computation on OHLCV history, `Lightweight Charts` candlestick chart with SMA20/SMA50 overlays, RSI & MACD sub-charts, full indicator panel, and an **"Analyse with AI"** trigger (`/api/analysis`) displaying summary, strengths, risks, recommendation, and price target.
6. **AI Trading Signals (`/signals`)**: Filterable by signal type and confidence tier (`High 75%+` / `Medium` / `Low`), with a **"Generate New"** button (`POST /api/signals`). Displays confidence bars, factor breakdown, target, stop-loss, timeframe, and reasoning.
7. **Portfolio Manager (`/portfolio`)**: Pre-loaded with 5 default stocks (`RELIANCE`, `TCS`, `HDFCBANK`, `INFY`, `ICICIBANK`). Includes Total Value, Total P&L, Today's P&L, and Invested Amount cards, Recharts sector allocation donut chart, and Add/Remove position modals.
8. **Market Sentiment (`/sentiment`)**: 0–100 sentiment gauge, Bullish/Neutral/Bearish stock counts, 30-day trend line chart (`Recharts`), stock-wise sentiment table, and recent news feed (up to 10 articles).
9. **Macro Indicators (`/macro`)**: Tracks **14 Indian macroeconomic indicators** across 4 categories with impact badges (`HIGH`/`MEDIUM`/`LOW`):
   - **Monetary:** RBI Repo Rate, Reverse Repo, CPI Inflation, WPI Inflation
   - **Fiscal:** GDP Growth, Fiscal Deficit, IIP
   - **Trade:** Forex Reserves, Trade Deficit, USD/INR
   - **Market:** India VIX, FII Flows, DII Flows, 10-yr G-Sec Yield
   - Includes **"AI Analysis"** (`POST /api/macro`) generating market outlook and impact across 8 sectors (Banking, IT, Pharma, Auto, FMCG, Energy, Metals, Infrastructure).
10. **Risk Management (`/risk`)**: Portfolio Beta, Sharpe Ratio, Max Drawdown, Annual Volatility, 95% VaR, Sortino Ratio, Calmar Ratio, Beta-based risk rating banner, risk alerts (`CONCENTRATION`, `VOLATILITY`, `DRAWDOWN`), Top Risk Contributors, and an interactive **Position Sizing Calculator** (outputs recommended quantity, investment, risk %, and 1:2 R:R target).

</details>

---

## 🗄️ Database Schema (`Prisma + PostgreSQL / NeonDB`)

| Model | Purpose |
| :--- | :--- |
| `User` | Synced with Clerk; owns portfolios, watchlists, signals, alerts, and trade history |
| `Stock` | NSE/BSE equity metadata (price, P/E ratio, market cap, sector) |
| `Portfolio` | Named user portfolio container |
| `PortfolioItem` | Individual stock holding (`symbol`, `qty`, `avg buy price`) |
| `Watchlist` | Named user watchlist container |
| `WatchlistItem` | Tracked stock inside a watchlist (unique per watchlist) |
| `TradingSignal` | `BUY` / `SELL` / `HOLD` signal with confidence, factor scores, target, and stop-loss |
| `NewsArticle` | Financial news item with sentiment label (`BULLISH` / `BEARISH` / `NEUTRAL`) and score |
| `MacroIndicator` | Indian macroeconomic metrics (GDP, CPI/WPI, FII flows, VIX, repo rates, etc.) |
| `Alert` | Per-user price alert (`ABOVE`, `BELOW`, `PERCENT_CHANGE`) |
| `TradeHistory` | Historical log of `BUY` / `SELL` transactions with execution price and quantity |

---

## 🔌 API Reference

### ⚡ Next.js Route Handlers (`/app/api`)

| Endpoint | Methods | Description |
| :--- | :--- | :--- |
| `/api/stocks` | `GET` | Returns all 51 Indian stocks with live-simulated prices (seeded RNG, 3-second tick during IST market hours). |
| `/api/signals` | `GET`, `POST` | `GET` returns 5-minute cached signals for top 20 stocks. `POST` accepts `{ symbol }` for a fresh Gemini signal or `{ generateAll: true }` to regenerate all. |
| `/api/portfolio` | `GET`, `POST`, `DELETE` | Fetch portfolio with live P&L/sector weights, add or average into positions, or remove via `?symbol=XYZ`. |
| `/api/macro` | `GET`, `POST` | `GET` returns 14 Indian macro indicators. `POST` runs Gemini macro & sector impact analysis. |
| `/api/sentiment` | `GET` | Generates and scores news across 15 stocks, computing stock-level sentiment, overall score, and a 30-day trend series. |
| `/api/analysis` | `POST` | Runs a deep-dive analysis for a symbol (quote + TA + Gemini sentiment + Gemini signal + full written report). |
| `/api/watchlist` | `GET`, `POST`, `DELETE` | In-memory watchlist management (defaults to `RELIANCE`, `TCS`, `HDFCBANK`, `INFY`, `ICICIBANK`). |
| `/api/chat` | `POST` | Multi-turn Gemini trading assistant tailored for Indian markets, technicals, and portfolio help. |

### 🐍 Optional Python FastAPI Backend (`/python` — Port `8000`)

Configured with CORS for `localhost:3000` and Vercel deployments. Provides extended ML and NLP endpoints:

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/api/technical-analysis` | `POST` | Full Python TA suite (SMA, EMA, RSI, MACD, Bollinger Bands, ATR, Stochastic) from OHLCV data. |
| `/api/predict` | `POST` | `SimpleLSTMPredictor` — exponential smoothing + linear trend slope price forecasting for horizon $N$ days with decaying confidence intervals. |
| `/api/rl-signal` | `POST` | `RLSignalGenerator` — extracts 7 features (RSI, price/SMA20, volume ratio, H-L range, 5d momentum, 20d return, volatility) to compute simulated Q-values, action, and confidence (40–95%). |
| `/api/sentiment` | `POST` | Rule/keyword-based NLP sentiment scoring on headlines (`BULLISH` / `BEARISH` / `NEUTRAL` + key phrases). |
| `/api/market-status` | `GET` | IST-aware NSE market open/close status. |
| `/health` | `GET` | Service health check. |

---

## 📚 Core TypeScript Libraries (`/lib`)

<details>
<summary><strong>🧩 Expand Core Library Modules</strong></summary>

<br/>

- **`indian-stocks.ts`**: 51 NSE stocks with base prices and sectors, deterministic `SeededRandom` engine, `getMockStockData()`, `generateHistoricalData()` (OHLCV with upward drift), `getIndianMarketStatus()` (IST-aware), `getTopMovers()`, `searchStocks()`, and `getSectors()`.
- **`technical-analysis.ts`**: Pure TypeScript implementations of `calculateSMA`, `calculateEMA`, `calculateRSI(14)`, `calculateMACD(12, 26, 9)`, `calculateBollingerBands(20, 2)`, `calculateSupportResistance`, `detectTrend`, `calculateMomentum`, `analyzeVolume`, `generateTechnicalSignal`, `calculateAllIndicators`, and chart data formatters (`prepareChartData`, `prepareRSIData`, `prepareMACDData`).
- **`gemini.ts`**: Wrapper around `@google/generative-ai` (`gemini-2.5-flash-lite`) exposing `analyzeStockSentiment`, `generateTradingSignal`, `analyzeMacroImpact`, `getMarketSummary`, and `analyzeFullStock` — each with deterministic fallbacks if the API key is absent or a request fails.
- **`types.ts`**: Complete TypeScript domain interfaces (`StockQuote`, `OHLCVData`, `TechnicalIndicators`, `TradingSignal`, `SentimentAnalysis`, `MacroIndicator`, `Portfolio`, `RiskMetrics`, `PositionSizing`, `ApiResponse<T>`, and chart types).
- **`utils.ts`**: Currency/price/date formatters, colour helpers (`getChangeColor`, `getSentimentColor`), `generateMockNewsHeadlines`, and `cn` class merger.

</details>

---

## ⚡ Getting Started

### 📋 Prerequisites
- **Node.js** `18+` & **npm**
- **PostgreSQL** database (e.g., [NeonDB](https://neon.tech))
- **Clerk** application credentials
- **Google Gemini API Key** *(optional — deterministic fallbacks engage if omitted)*
- **Python 3.9+** *(only required for the optional FastAPI ML backend)*

### 🔑 Environment Variables

Create a `.env.local` file in the project root:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_...
CLERK_SECRET_KEY=sk_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard

# Database (PostgreSQL / NeonDB)
DATABASE_URL=postgresql://...

# Google Gemini AI
GEMINI_API_KEY=AIza...
```

### 🚀 Installation & Local Development

```bash
# 1. Install frontend & API dependencies
npm install

# 2. Configure environment variables
cp .env.example .env.local
# Populate CLERK keys, DATABASE_URL, and GEMINI_API_KEY

# 3. Push Prisma schema to PostgreSQL
npm run db:push

# 4. Start the Next.js development server (http://localhost:3000)
npm run dev
```

#### 🐍 Running the Optional Python ML Backend

```bash
cd python
pip install -r requirements.txt
python main.py
# Runs at http://localhost:8000
```

---

## 🧠 Key Design Decisions

1. **Deterministic Seeded Market Simulation**: Live prices use a seeded RNG tied to 3-second market ticks so concurrent API requests always return consistent quotes for any symbol at a given timestamp.
2. **IST Market-Hours Awareness**: Price ticks automatically freeze at the last closing state outside NSE trading hours (**9:15 AM – 3:30 PM IST**, Monday–Friday).
3. **5-Minute Server-Side Signal Cache**: Prevents redundant 20-stock technical analysis recomputation on every dashboard or screener poll.
4. **Resilient AI Fallbacks**: Every Gemini integration degrades gracefully to deterministic technical-indicator outputs if `GEMINI_API_KEY` is missing or rate-limited.
5. **Standalone Next.js Architecture**: The FastAPI Python backend is strictly optional — the web app operates end-to-end using pure TypeScript modules under `/lib`.
6. **Lightweight Prototyping State**: Portfolio and watchlist mutations currently persist in module-level memory (resetting on server restart), while the complete Prisma schema is ready for full PostgreSQL persistence.

---

## 📂 Project Structure

<details>
<summary><strong>🗂️ Expand Folder Tree</strong></summary>

```text
trading-main/
├── app/
│   ├── layout.tsx                  # Root layout (ClerkProvider, ThemeProvider, fonts)
│   ├── page.tsx                    # Public landing page
│   ├── globals.css                 # Global styles & Tailwind config
│   ├── (auth)/
│   │   ├── sign-in/[...sign-in]/
│   │   └── sign-up/[...sign-up]/
│   ├── (dashboard)/
│   │   ├── layout.tsx              # Protected shell (Sidebar + Header)
│   │   ├── dashboard/page.tsx      # Main overview dashboard
│   │   ├── stocks/
│   │   │   ├── page.tsx            # 51-stock screener
│   │   │   └── [symbol]/page.tsx   # Deep stock chart & AI analysis
│   │   ├── portfolio/page.tsx      # Portfolio holdings & allocation
│   │   ├── signals/page.tsx        # AI trading signals
│   │   ├── sentiment/page.tsx      # Sentiment & news analytics
│   │   ├── macro/page.tsx          # Indian macroeconomic tracker
│   │   └── risk/page.tsx           # Risk metrics & position sizing
│   └── api/                        # Next.js API Route Handlers
├── components/
│   ├── layout/                     # header.tsx, sidebar.tsx, mobile-nav.tsx
│   ├── dashboard/                  # Market overview, signals, sentiment, top movers, portfolio
│   ├── charts/                     # Candlestick, RSI, MACD & allocation charts
│   ├── signals/                    # Signal cards & badges
│   ├── stocks/                     # Sortable stock tables
│   └── ui/                         # shadcn/ui primitives (21 files)
├── lib/
│   ├── gemini.ts                   # Gemini 2.5 Flash Lite wrapper + fallbacks
│   ├── indian-stocks.ts            # 51 NSE stocks + seeded live engine
│   ├── technical-analysis.ts       # Pure TS technical indicators
│   ├── types.ts                    # Shared TypeScript interfaces
│   ├── utils.ts                    # Formatting & helper utilities
│   └── prisma.ts                   # Prisma client singleton
├── prisma/
│   └── schema.prisma               # PostgreSQL database schema
├── python/
│   ├── main.py                     # FastAPI application (port 8000)
│   ├── ml_models.py                # SimpleLSTMPredictor & RLSignalGenerator
│   ├── technical_analysis.py       # Python TA computations
│   ├── sentiment_analyzer.py       # NLP headline sentiment scorer
│   └── requirements.txt
├── middleware.ts                   # Clerk route protection
├── next.config.ts
├── tailwind.config.ts
└── package.json
```

</details>
