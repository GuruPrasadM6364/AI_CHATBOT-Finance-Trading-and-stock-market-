FinBot — AI Trading & Stock Market Assistant

An interactive, real-time AI trading and financial analysis assistant built with **Streamlit**, **yfinance**, and **Groq LLMs** (`Llama 3.3 70B`, `Llama 3.1 8B`, `Mixtral 8x7B`, `Gemma 2 9B`). FinBot combines live market data and custom technical indicator calculations with domain-restricted LLM reasoning.

Live Demo: [https://streamlit.app](https://streamlit.app)

---

Key Features

Real-Time Market Data & Metric Cards: Fetches live quotes, intraday percentage changes, 52-week ranges, market cap, P/E ratios, EPS, beta, profit margins, and ROE via `yfinance` with TTL caching.
Automated Technical Indicator Engine: Computes RSI (14), MACD (12, 26, 9), SMA (20/50/200), Bollinger Bands, ATR (14), Stochastic %K, and volume ratios from 6-month historical OHLCV data.
Intent Classification & Entity Extraction: Automatically classifies user queries (`PRICE`, `TECH`, `FUND`, `TRADE`, `NEWS`, `OPTIONS`, `CRYPTO`, `MACRO`, `RISK`) and extracts stock/crypto tickers from natural language (`$TSLA`, company names, or ticker symbols).
Domain Guardrails: Enforces strict system-level guardrails so the assistant stays focused strictly on stocks, trading, crypto, macroeconomics, and investing.
Sidebar Market Dashboard: Includes an instant ticker lookup tool and live tracking for S&P 500 (`SPY`), NASDAQ 100 (`QQQ`), Dow Jones (`DIA`), and VIX (`^VIX`).

---
Architecture

text
User Query
   │
   ├──► Intent Classifier (PRICE / TECH / FUND / TRADE / OPTIONS / MACRO / RISK)
   ├──► Ticker Extractor (Regex + Company-to-Ticker Mapping + Conversation Context)
   │
   ▼
MarketService (Cached yfinance Pipeline)
   ├──► Live Fundamentals (Price, Market Cap, P/E, EPS, Margins, ROE)
   └──► Technicals Engine (RSI, MACD, Bollinger Bands, ATR, Moving Averages)
   │
   ▼
Groq LLM Inference (Context-Injected Prompt + Finance Guardrails) ──► Streamlit UI + Metric Cards

---

## 🛠️ Tech Stack

- **Frontend & UI:** Streamlit (Custom Dark Theme CSS, Metric Cards, Chat Interface)
- **LLM Inference:** Groq API (`llama-3.3-70b-versatile`, `llama-3.1-8b-instant`, `mixtral-8x7b-32768`, `gemma2-9b-it`)
- **Market Data & Analytics:** `yfinance`, `pandas`, `numpy`

---

## 🚀 Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd AI_CHATBOT-Finance-Trading-and-stock-market-
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Add your free Groq API key:**
   Get a free key at [https://groq.com](https://groq.com) and either set it in a `.env` file (`GROQ_API_KEY=gsk_...`) or enter it directly in the app sidebar.

4. **Launch the app:**
   ```bash
   streamlit run app.py
   ```

---

> *Disclaimer: FinBot is built for educational and analytical purposes only and does not constitute personalized financial advice.*
