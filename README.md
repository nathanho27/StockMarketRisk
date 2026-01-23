# CryptoMarketTracker

## Risk-Adjusted Performance Analysis for Crypto Assets

Most crypto dashboards answer one question:  
**“What is the price doing?”**

CryptoMarketTracker answers a better set of questions:

- Is the asset recovering or still far from its previous peak?
- Is the return worth the volatility and risk?
- What is the worst historical loss an investor could have experienced?
- Is the current market environment calm or unstable?

This project pulls historical crypto price data, stores it in a SQLite database for structured querying, computes performance and risk KPIs in Python, and visualizes insights through an interactive Tableau dashboard.

The goal is not to visualize price movement.  
The goal is to **measure performance**.

---

## Table of Contents
- [Live Dashboard](#live-dashboard)
- [Overview](#overview)
- [What Makes This Useful](#what-makes-this-useful)
- [Performance KPIs](#performance-kpis-investment-focused)
- [Market Behavior KPIs](#market-behavior-kpis-analytics-focused)
- [Pipeline Overview](#pipeline-overview)
- [Repository Structure](#repository-structure)
- [Tech Stack](#tech-stack)
- [KPIs and Metrics Calculated](#kpis-and-metrics-calculated)
- [How to Run](#how-to-run)
- [Insights Observed](#insights-observed)
- [Summary](#summary)

---

## Live Dashboard

**Tableau Public**  
https://public.tableau.com/app/profile/nathan.ho2158/viz/CryptoMarketTrackerBTCETH/Dashboard1

The dashboard includes:

- Interactive asset selection (BTC and ETH)
- Price trends with moving average overlays
- Daily returns and volatility behavior
- Visual exploration of short-term momentum

The dashboard will be rebuilt after completion of the current dashboards.

---

## Overview

CryptoMarketTracker is an analytics-driven crypto project focused on **risk-adjusted performance**, not speculative price movement.

Rather than stopping at charts, the project quantifies downside risk, volatility regimes, drawdowns, and recovery dynamics to provide a more complete view of how crypto assets behave across market conditions.

The pipeline is fully reproducible and designed to support both exploratory analysis and structured KPI reporting.

---

## What Makes This Useful

Most crypto analysis stops at price.  
This project focuses on **performance in context**.

By measuring drawdowns, volatility, and return efficiency, CryptoMarketTracker allows users to evaluate whether gains are worth the associated risk rather than reacting to price movement alone.

---

## Performance KPIs (Investment Focused)

- **Percent From All-Time High**  
  Measures how far the asset still needs to recover from prior peaks

- **Sharpe Ratio (Annualized)**  
  Evaluates return relative to volatility and risk

- **Maximum Drawdown**  
  Captures the worst historical loss from peak to trough

- **Win Rate (Overall and Rolling 90 Days)**  
  Measures how often the asset closes positive

---

## Market Behavior KPIs (Analytics Focused)

- **30-Day Correlation vs Bitcoin**  
  Detects whether an asset behaves independently or simply tracks BTC

- **Volatility Regime Classification**  
  Labels market environments as Low, Medium, or High volatility

---

## Pipeline Overview

1. Raw historical price data is pulled or imported into `data/raw/`
2. `LoadToSQLite.py` loads all CSV files into a SQLite database and enforces schema
3. `SQL.ipynb` builds a daily summary table with OHLC data, volume, and returns
4. `BtcKPI.ipynb` calculates performance and risk KPIs
5. `ExportExcel.py` exports clean KPI tables for Tableau and external analysis
6. Tableau consumes final exports for interactive visualization

No manual transformations.  
No spreadsheet cleanup.  
Fully reproducible.

---

## Repository Structure

```
CryptoMarketTracker/
│── Workbook/              # Tableau workbook
│── data/raw/              # Historical CSV price data
│── exports/               # Exported KPI tables and output files
│── BtcKPI.ipynb           # KPI and performance analysis notebook
│── SQL.ipynb              # SQL queries and daily aggregation logic
│── LoadToSQLite.py        # Loads raw CSVs into SQLite
│── DataFetch.py           # Data pull script (optional)
│── ExportExcel.py         # Exports SQLite tables to Excel
│── CryptoData.db          # SQLite database (not committed; ignored via .gitignore)
│── README.md
└── .gitignore
```

---

## Tech Stack

- Python (pandas, numpy, sqlite3, matplotlib)
- SQLite for structured storage
- Jupyter Notebooks for analysis
- Tableau for dashboard visualization
- Git and GitHub for version control

---

## KPIs and Metrics Calculated

### Core Performance Metrics
- Percent From All Time High
- Sharpe Ratio (annualized)
- Max Drawdown

### Market Behavior Metrics
- 30-day correlation vs Bitcoin
- Win Rate (all time and rolling 90 days)
- Volatility regime classification (Low / Medium / High)

These metrics answer:

- Is the asset recovering or still far from previous highs?
- Is it generating return efficiently relative to volatility?
- What is the worst-case historical decline?
- Is the asset behaving independently or following market beta?
- Is today’s volatility environment stable or elevated?

---

## How to Run

1. Load all CSV price data into SQLite  
   ```sh
   python LoadToSQLite.py
   ```

2. Build aggregated daily tables  
   Open and run:
   ```
   SQL.ipynb
   ```

3. Compute performance and risk KPIs  
   Open and run:
   ```
   BtcKPI.ipynb
   ```

Results are exported to:

```
exports/coreKpis.csv
exports/extraKpis.csv

```
---
## Insights observed

During the build, several patterns showed up:

BTC’s Sharpe ratio improves significantly only when volatility shifts into low regime

ETH shows higher upside during positive momentum but worse drawdown severity

High volatility regimes consistently follow large negative daily return clusters

Correlation increases during market stress (flight-to-Bitcoin behavior)

The project made it obvious that:

Crypto returns are only impressive when viewed in context of risk.
---

## Summary

Price charts show movement.  
This project measures performance.

By combining database storage, Python-based analytics, and a Tableau front end, it enables both quantitative KPI analysis and intuitive visualization. The pipeline is modular, reusable, and can be scaled to additional assets or time periods.

