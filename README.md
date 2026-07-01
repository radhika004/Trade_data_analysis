# Crypto Trader Performance vs Market Sentiment Analysis

## Overview
This project explores the relationship between trader performance and market sentiment (Fear & Greed) using historical trading data from Hyperliquid, merged with the Bitcoin Fear & Greed Index. The goal is to uncover hidden patterns in trading behavior and profitability, and to derive data-driven trading strategy recommendations.

## Objective
> Explore the relationship between trader performance and market sentiment, uncover hidden patterns, and deliver insights that can drive smarter trading strategies.

## Datasets

### 1. Historical Trader Data (Hyperliquid)
Trade-level log — one row per executed trade.

| Column | Description |
|---|---|
| Account | Trader wallet address (unique trader ID) |
| Coin | Cryptocurrency/asset traded |
| Execution Price | Price at which the trade executed |
| Size Tokens | Quantity of tokens traded |
| Size USD | Dollar value of the trade (Execution Price × Size Tokens) |
| Side | BUY or SELL |
| Timestamp IST | Trade timestamp (IST) |
| Start Position | Position size before this trade |
| Direction | Buy/Sell direction indicator |
| Closed PnL | Realized profit/loss when a position is closed |
| Transaction Hash | Blockchain transaction ID (identifier only) |
| Order ID | Unique order identifier |
| Crossed | Whether the order matched instantly |
| Fee | Trading fee paid |
| Trade ID | Unique trade identifier |
| Timestamp | Unix timestamp (ms) |

### 2. Bitcoin Fear & Greed Index
Daily market sentiment data.

| Column | Description |
|---|---|
| timestamp | Unix timestamp |
| value | Fear & Greed Index score (0–100) |
| classification | Extreme Fear / Fear / Neutral / Greed / Extreme Greed |
| date | Human-readable date |

**Index scale:** 0–24 Extreme Fear · 25–49 Fear · 50 Neutral · 51–74 Greed · 75–100 Extreme Greed

### Merged Dataset
The two datasets are joined on `Date`, so every trade is tagged with the market sentiment for that day — enabling sentiment-aware trader analysis.

## Project Workflow

1. **Data Loading & Cleaning** — load CSVs, fix datetime parsing, merge on date
2. **Exploratory Data Analysis (EDA)** — trade counts, unique traders/coins, buy/sell split, profit distribution
3. **Trader Profiling & Leaderboard** — top/bottom traders, win rate, ROI, consistency (Sharpe-like score)
4. **Sentiment Analysis** — profit, volume, and behavior across Fear/Greed categories
5. **Coin Analysis** — profitability and performance by coin and by coin × sentiment
6. **Time-Based Analysis** — hourly, daily, weekday, monthly, and session-based patterns
7. **Correlation Analysis** — relationships between price, size, fee, PnL, and sentiment value
8. **Statistical Validation** — ANOVA, t-test, chi-square tests with effect sizes (Eta², Cramér's V)
9. **Risk & ROI Analysis** — profit-to-investment ratio, trader consistency, risk-adjusted scoring
10. **Key Findings & Strategy Recommendations** — actionable, evidence-backed trading strategies

## Key Findings

- **Sentiment ≠ Profit predictor:** correlation between Fear & Greed value and Closed PnL is ~0.008 (negligible); Fear vs Greed profit difference is not statistically significant (t-test p = 0.064).
- **Buy/Sell behavior IS sentiment-driven:** chi-square test confirms trading side depends heavily on sentiment (p ≈ 1.44e-69) — contrarian buying in Fear, selling in Greed.
- **Coin choice matters a lot:** ANOVA shows highly significant profit differences across coins (p ≈ 2.88e-62); e.g., SOL outperformed BTC/ETH despite far lower trade volume.
- **Size ≠ guaranteed profit:** weak correlation (0.124) between trade size and PnL; larger trades increase both potential profit and potential loss (funnel effect).
- **Profit concentration:** a small number of accounts generate the majority of total profits; performance varies widely even under identical market sentiment.
- **Consistency matters more than gross profit:** the highest-profit trader has high volatility (PnL std ≈ $4,692) and a poor risk-adjusted score; the best risk-adjusted trader is not the top by raw profit.

## Tools & Libraries
- Python, pandas, numpy
- matplotlib, seaborn (visualization)
- scipy.stats (ANOVA, t-test, chi-square)

## How to Use
1. Place `historical_data.csv` and `fear_greed_index.csv` in the project folder.
2. Run the merge script to generate `merged_dataset.csv`.
3. Open `new.ipynb` and run cells sequentially — each section is organized by analysis stage (see Workflow above).
4. Review the markdown cells for insights and the final section for strategy recommendations.

## Disclaimer
All findings and strategies are derived from historical, in-sample data. They represent observed patterns, not guarantees of future performance. This analysis is for educational purposes and is not financial advice.
