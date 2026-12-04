# NSE Sector-Wise 3-Candle Momentum & Volume Scanner

**A Python-based quantitative market screening tool for analysing short-term price momentum, volume expansion, relative strength, and industry-level performance across stocks belonging to NSE sectoral and thematic indices.**

[![Open In Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TusharQLab/3-candle-sectorwise-momentum-scanner/blob/main/notebooks/3_candle_sectorwise_momentum_scanner.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Market](https://img.shields.io/badge/Market-NSE%20India-orange)
![Analysis](https://img.shields.io/badge/Analysis-Quantitative%20Screening-green)

---

## Overview

The **NSE Sector-Wise 3-Candle Momentum & Volume Scanner** is a quantitative research project designed to analyse stocks across 34 NSE sectoral and industry index constituent files.

The scanner combines multiple index constituent datasets, removes duplicate stock symbols while preserving their associated industry classifications, and retrieves historical daily OHLCV data using Yahoo Finance (`yfinance`).

It evaluates stocks based on:

- **3-Candle Momentum:** Identifies stocks with relatively strong recent price movements.
- **5-Candle Momentum:** Provides an additional short-term performance comparison.
- **Volume Expansion:** Compares recent trading volume against its longer-term average.
- **Relative Strength:** Measures stock performance against the NIFTY 50.

The results are ranked by 3-candle returns and presented alongside industry-level statistics in a structured Excel report.

The objective is to make short-term market movements and industry-level participation easier to examine through quantitative data.

## Key Features

### 1. Sector & Industry Universe

- 34 NSE sectoral and industry index constituent CSV files.
- Original dataset: 687 rows and 469 unique stock symbols.
- Automatic duplicate detection and merging.
- Preserves multiple industry classifications for stocks appearing in different indices.
- Supports updated constituent files.

### 2. Historical Market Data

- Daily OHLCV historical data.
- Yahoo Finance (`yfinance`) as the market data source.
- NSE stock symbols mapped to Yahoo Finance `.NS` tickers.
- NIFTY 50 benchmark (`^NSEI`).
- Historical data retrieval for configured lookback periods.

### 3. Price Momentum Analysis

- 3-candle percentage returns.
- 5-candle percentage returns.
- Ranking based on 3-candle returns.
- Configurable Top N stock selection.
- Calculations based on trading candles rather than calendar days.

### 4. Volume Analysis

- Average volume of the latest 3 candles.
- Comparison against the 500-candle average volume.
- Volume expansion ratio.
- Identification of stocks experiencing increased trading activity.

### 5. Relative Strength Analysis

- Stock performance relative to NIFTY 50.
- Benchmark comparison over the same lookback period.
- Identification of stocks outperforming or underperforming the benchmark.

### 6. Industry-Level Analytics

- Industry-wise stock count.
- Percentage contribution to the Top N list.
- Average, maximum and minimum 3-candle returns.
- Average volume expansion.
- Average relative strength against NIFTY 50.
- Industry ranking based on average 3-candle return.

### 7. Data Quality & Validation

- Individual stock failure handling.
- Insufficient historical data detection.
- Reporting of failed downloads and exclusion reasons.
- Data freshness checks to identify stocks carrying older candles.
- Processing summary with input files, stock counts and configuration details.

---

## Repository Structure

```text
3-candle-sectorwise-momentum-scanner/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── 3_candle_sectorwise_momentum_scanner.ipynb
│
├── input_files/
│   ├── ind_NiftyCement_list.csv
│   ├── ind_nifty500Healthcare_list.csv
│   ├── ind_niftyCapitalGoods_list.csv
│   └── ... (34 constituent CSV files)
│
├── outputs/
    └── (Example Excel reports)
```

---

## Getting Started

### Google Colab (Recommended)

No local Python installation is required.

**Step 1. Open the notebook**

Click the Google Colab badge at the top of this README.

**Step 2. Prepare the input files**

Upload the 34 NSE sectoral and industry index constituent CSV files from:

`input_files/`

The notebook uses these files to construct the stock universe.

**Step 3. Install dependencies**

Run the installation cell in the notebook.

Required libraries are also listed in `requirements.txt`.

**Step 4. Execute the notebook**

Run all notebook cells sequentially, from top to bottom.

**Recommended execution time: After 6:00 PM IST on trading days.**

The scanner retrieves daily market data through Yahoo Finance. Running after market close allows time for the latest daily candle to become available.

Yahoo Finance updates are not guaranteed to be immediate. Check the data freshness information before relying on the results.

**Step 5. Generate the Excel report**

After successful execution, download the generated Excel report from Google Colab.

---

## Methodology

The scanner calculates the following metrics using historical daily price and volume data.

| Metric | Calculation |
|---|---|
| 3-Candle Return | (Latest Close / Close 3 candles ago − 1) × 100 |
| 5-Candle Return | (Latest Close / Close 5 candles ago − 1) × 100 |
| Volume Expansion | Average volume of latest 3 candles / Average volume of latest 500 candles |
| Relative Strength | Stock return − NIFTY 50 return over the same lookback |

**Ranking Method:** Stocks are ranked in descending order of 3-candle returns.

**Industry Classification:** Duplicate symbols are consolidated while retaining all associated industry classifications, allowing stocks to contribute to multiple relevant industry summaries.

**Trading Session Handling:** Calculations use trading candles rather than calendar-day intervals. The scanner should preferably be executed after 6:00 PM IST to allow Yahoo Finance to publish the latest daily data.

---

## Output & Excel Report

The scanner generates a date-stamped Excel workbook:

`3_mov_DD-MM-YYYY.xlsx`

### 1. Top Stocks

Contains the ranked stock-level analysis.

| Column | Description |
|---|---|
| Rank | Position based on 3-candle return |
| Symbol | NSE trading symbol |
| Company Name | Company name |
| Industry | Associated industry classifications |
| 3-Candle Return (%) | Recent price performance |
| 5-Candle Return (%) | Additional momentum measurement |
| Volume Expansion (x) | Recent volume relative to its longer-term average |
| RS vs NIFTY 50 (%) | Relative performance against the benchmark |

The table also includes Average, Median and Standard Deviation statistics.

### 2. Industry Summary

Provides an aggregated view of industry-level performance.

| Column | Description |
|---|---|
| Industry | Industry classification |
| Stocks | Number of stocks |
| % of Top List | Industry representation |
| Avg 3-Candle Return (%) | Average industry return |
| Max 3-Candle Return (%) | Highest stock return |
| Min 3-Candle Return (%) | Lowest stock return |
| Avg Volume Expansion (x) | Average volume expansion |
| Avg RS vs NIFTY 50 (%) | Average relative strength |

Industries are sorted by average 3-candle return.

### 3. Processing Summary

Provides information about the scanning process:

- Number of input files.
- Total input rows.
- Unique stock symbols.
- Successfully processed stocks.
- Failed or skipped stocks.
- Configuration used during execution.

### 4. Failed Stocks

Lists stocks that could not be processed because of download failures or insufficient historical data, along with their respective reasons.

### Sample Output

The Excel workbook included in this repository is provided **only to demonstrate the report structure and visual presentation**. It is not a live market scan or a stock recommendation.

---

## Data Sources & Limitations

### NSE Index Constituents

The input CSV files were originally downloaded on **14 August 2026** from the official Nifty Indices website.

Index constituents can change over time due to additions, removals and periodic index rebalancing.

Users should download the latest constituent files before running the scanner.

Official source:

[https://www.niftyindices.com/indices/equity/sectoral-indices](https://www.niftyindices.com/indices/equity/sectoral-indices)

### Yahoo Finance

- Market data is retrieved using the `yfinance` Python library.
- Yahoo Finance is an unofficial market data source.
- Data may be delayed, incomplete or contain missing observations.
- Thinly traded securities may carry older candles.
- Latest daily data availability is not guaranteed immediately after market close.

### Google Colab

Colab storage is temporary. Download generated Excel reports and any required scan logs before ending the session.

---

## Configuration

The scanner parameters are maintained in a single configuration block.

| Parameter | Purpose |
|---|---|
| `RETURN_LOOKBACK_1` | First return lookback period |
| `RETURN_LOOKBACK_2` | Second return lookback period |
| `VOLUME_LOOKBACK_SHORT` | Short-term volume period |
| `VOLUME_LOOKBACK_LONG` | Long-term volume period |
| `RS_LOOKBACK` | Relative strength lookback period |
| `TOP_N` | Number of stocks in the ranked list |
| `NIFTY50_TICKER` | Benchmark ticker |

These parameters can be modified to experiment with different screening configurations.

---

## Future Improvements

- Forward-return analysis over 3, 5, 10 and 20 trading days.
- Historical hit-rate and expectancy analysis.
- Decile-based momentum analysis.
- Correlation analysis between momentum and volume expansion.
- Historical industry rotation analysis.
- Market-regime classification.
- Automated constituent updates and report generation.

No profitability or trading-edge claims are made until the relevant historical testing and validation are completed.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| yfinance | Historical market data retrieval |
| OpenPyXL | Excel report generation |
| Google Colab | Notebook execution |

---

## Disclaimer

This project is developed strictly for **educational, analytical and quantitative research purposes**.

- This scanner does not provide investment advice, trading signals or buy/sell recommendations.
- Stocks appearing in the ranked list should not automatically be considered investment opportunities.
- The included Excel workbook is an illustrative example of the report format, not a recommendation to trade any security.
- Historical price movements and volume expansion do not guarantee future performance.
- Market data accuracy depends on the availability and reliability of the external data provider.

Users are responsible for independently verifying market data and conducting their own research before making financial decisions.

---

## Author

**TusharQLab**

GitHub: [@TusharQLab](https://github.com/TusharQLab)

If you find this project useful for quantitative research, experimentation or learning, consider giving the repository a ⭐.

---

*Built for systematic market screening, quantitative analysis and data-driven research.*
