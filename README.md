# Bitcoin Sentiment vs Hyperliquid Trader Performance

Professional end-to-end analytics project for exploring how Bitcoin market sentiment relates to trader behavior and profitability on Hyperliquid.

## Project Overview

This project combines two datasets:

1. Bitcoin Fear & Greed Index, which provides daily sentiment classification and score.
2. Historical Hyperliquid trader execution data, which contains account-level trading activity, trade size, execution price, side, timestamp, fees, and realized PnL.

The notebook cleans both datasets, merges them on date, and analyzes how sentiment regimes relate to trade activity, risk-taking, and profitability.

## Folder Structure


## Tools Used


## Workflow

1. Load and inspect both datasets.
2. Clean column names, convert dates and timestamps, and remove duplicates.
3. Merge the datasets using a common date column.
4. Run sentiment, activity, profitability, and trader-level EDA.
5. Compare behavior in fear and greed regimes.
6. Compute advanced correlation and consistency analysis.
7. Summarize insights and trading recommendations.
## Key Findings

The notebook is designed to surface:

- Whether traders increase size or activity during Greed and Extreme Greed.
- Whether realized PnL improves in bullish sentiment regimes.
- Which traders are profitable, active, and consistent.
- Whether sentiment appears to be a useful signal for risk management.

## Project Objective

Measure and interpret the relationship between the Bitcoin Fear & Greed Index and execution-level trader behavior, and produce actionable intelligence for a trading desk: risk rules, position-sizing guidance, and trader monitoring recommendations.

## Datasets

- `fear_greed_index.csv` — daily sentiment score and classification.
- `historical_data.csv` — Hyperliquid execution-level trades (account, side, size USD, timestamps, closed PnL, fees, identifiers).

## Workflow Summary

1. Project setup and environment.  
2. Data cleaning and type normalization.  
3. Merge on calendar date and verify coverage.  
4. Exploratory Data Analysis: sentiment regimes, trade activity, PnL distributions.  
5. Advanced analysis: correlation, position sizing, trader consistency.  
6. Business insights and strategy recommendations.  
7. Conclusion and next steps (clustering, backtests, dashboard).

## Core Analyses Performed

- Sentiment distribution and time-series overview.  
- Trade activity and notional exposure by sentiment regime.  
- Profitability metrics (mean, median, total PnL, win/loss rates) by sentiment.  
- Risk metrics: average trade size, PnL volatility, buy/sell balance.  
- Trader-level analysis: top performers, activity leaders, stability scores.  
- Advanced: Pearson and Spearman correlation matrices, extreme-regime comparisons, size-bucket PnL analysis.

## Installation

Create a Python environment and install dependencies from `requirements.txt`:

```bash
python -m venv venv
venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

Open the notebook in Jupyter or VS Code and run cells sequentially. The notebook includes commentary and suggested charts for a recruiter-ready submission.

## How to Run

1. Install dependencies (see Installation).  
2. Start Jupyter: `jupyter lab` or open in VS Code.  
3. Run `notebook/analysis.ipynb` top-to-bottom.  

## Improvements & Next Steps

- Export cleaned data to `data/processed/`.  
- Build a sentiment-aware risk engine and dashboard.  
- Run backtests for dynamic position-sizing rules.  
- Add trader clustering and anomaly detection for surveillance.

## Folder Structure

- `data/` — raw datasets.  
- `data/processed/` — (optional) cleaned exports.  
- `notebook/analysis.ipynb` — main deliverable notebook.  
- `reports/figures/` — exported charts for presentations.

The notebook is also designed to surface whether traders increase size or activity during Greed and Extreme Greed, whether realized PnL improves in bullish sentiment regimes, and whether sentiment is useful for risk management and trader segmentation.

## How to Run

1. Install the dependencies listed in `requirements.txt`.
2. Open `notbook/analysis.ipynb` in Jupyter or VS Code.
3. Run the notebook from top to bottom.
4. Review the generated charts, tables, and business insights.

## Suggested Next Steps

- Export cleaned tables to `data/processed/`.
- Save notebook charts into `reports/figures/`.
- Add trader segmentation or clustering.
- Build a dashboard for sentiment-aware performance monitoring.