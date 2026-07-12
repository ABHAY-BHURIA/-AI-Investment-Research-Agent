# AI Investment Research Agent

An AI-powered web application that analyzes public companies and provides investment recommendations (Invest or Pass) using real-time financial data, recent news, and advanced Language Models.

## Overview
This project was built for the Altuni AI Labs take-home assignment. It takes a company name (or ticker), fetches live financial metrics and recent news, and uses an AI Agent to synthesize the data into a comprehensive analysis and a final "Invest" or "Pass" decision. 

The application is built with a premium dark-mode aesthetic featuring glassmorphism and smooth micro-animations.

## How to run it

### Prerequisites
- Node.js (v18 or higher recommended)
- npm, yarn, or pnpm
- An API Key from Google (Gemini) OR OpenAI.

### Setup Steps
1. **Unzip and enter the directory**:
   ```bash
   cd ai-investment-agent
   ```
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Configure Environment Variables**:
   Copy `.env.example` to a new file named `.env.local` and add your LLM API key.
   ```bash
   cp .env.example .env.local
   ```
   Open `.env.local` and add *either* your `GEMINI_API_KEY` or your `OPENAI_API_KEY`. (The app will detect which one is provided and use the appropriate model).

4. **Run the development server**:
   ```bash
   npm run dev
   ```
5. Open [http://localhost:3000](http://localhost:3000) in your browser.

## How it works

### Architecture
- **Frontend**: Next.js App Router (React), Vanilla CSS with CSS Modules, Lucide React (for icons), Google Fonts (Inter & Outfit).
- **Backend API**: Next.js Route Handlers (`/api/research`).
- **AI Agent (LangGraph.js)**: A stateful graph agent consisting of 4 nodes:
  1. `fetchFinancials`: Uses `yahoo-finance2` to scrape live market cap, P/E ratio, revenue growth, profit margins, etc.
  2. `fetchNews`: Uses `yahoo-finance2`'s search capability to pull the latest 5 news articles about the company.
  3. `analyzeInvestment`: An LLM step that ingests the financials and news to output a comprehensive pros/cons thesis.
  4. `makeDecision`: A final LLM step that strictly outputs JSON with an "Invest" or "Pass" decision and a short justification.

## Key decisions & trade-offs
- **Yahoo Finance instead of paid APIs**: I chose `yahoo-finance2` for both financial data and news because it is free and requires zero configuration (no API keys needed for reviewers). A paid tool like Tavily or Alpha Vantage would be better for production reliability.
- **Vanilla CSS vs Tailwind**: To strictly follow premium design guidelines without over-relying on utility frameworks, I used CSS modules to create a bespoke glassmorphic aesthetic.
- **LangGraph for Workflow**: Rather than a single massive LLM prompt, I used LangGraph to break the task into explicit sequential steps (Fetch Data -> Analyze -> Decide). This reduces hallucination and makes the AI reasoning transparent.
- **Trade-off on Testing**: Automated unit tests were omitted to focus entirely on agent logic and UI aesthetics within the time limit. 

## Example runs
- **Apple (AAPL)**:
  - **Data fetched**: Market Cap >$3T, strong profit margins, news about iPhone sales and AI features.
  - **Decision**: Invest.
  - **Reasoning**: Highlights massive cash reserves and consistent revenue growth, despite high valuation.
- **GameStop (GME)**:
  - **Data fetched**: High volatility, negative profit margins, news driven by retail trader sentiment.
  - **Decision**: Pass.
  - **Reasoning**: Fundamentals do not justify the current valuation; entirely speculative.

## What I would improve with more time
1. **Streaming Output**: Stream the LLM analysis tokens directly to the frontend using LangChain's event stream, so the user doesn't have to wait ~5 seconds for the final payload.
2. **More Data Sources**: Integrate SEC filings (10-K, 10-Q) using an RAG pipeline to give the AI deeper fundamental context.
3. **Interactive Charts**: Add a `recharts` or `chart.js` component to visualize the 52-week stock price trend fetched from Yahoo Finance.
4. **Caching**: Cache the LangGraph outputs for popular companies (like AAPL or TSLA) using Redis to save API costs and speed up response times.
