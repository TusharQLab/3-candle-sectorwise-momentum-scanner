# NSE Sector-Wise 3-Candle Momentum & Volume Scanner

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TusharQLab/3-candle-sectorwise-momentum-scanner/blob/main/notebooks/3_candle_sectorwise_momentum_scanner.ipynb)

A Python-based end-of-day scanner that analyses stocks from 34 NSE sectoral and industry index constituent files. It ranks stocks by 3-candle momentum, compares short-term returns, identifies volume expansion and measures relative strength against the NIFTY 50.

The scanner also provides industry-wise performance analytics through downloadable Excel reports.

## What It Does

1. **Stock Universe:** Reads 34 sector/industry index CSV files containing 687 rows and 469 unique stocks in the original dataset.
2. **Duplicate Handling:** Merges overlapping stocks into one record while preserving all associated industries.
3. **Market Data:** Downloads daily OHLCV data using Yahoo Finance (`yfinance`) for individual NSE stocks and the NIFTY 50.
4. **Momentum Analysis:** Calculates 3-candle and 5-candle returns using trading candles, not calendar days.
5. **Volume & Relative Strength:** Measures volume expansion and stock performance relative to the NIFTY 50.
6. **Ranking & Reporting:** Ranks stocks using 3-candle returns and generates an Excel report with stock-level and industry-level analytics.

## Key Metrics

| Metric | Calculation |
|---|---|
| 3-Candle Return | Percentage change in closing price over the last 3 trading candles. |
| 5-Candle Return | Percentage change in closing price over the last 5 trading candles. |
| Volume Expansion | Average volume of the last 3 candles ÷ average volume of the last 500 candles. |
| RS vs NIFTY 50 | Stock return minus NIFTY 50 return over the same lookback period. |

**Ranking metric:** 3-candle return.

## Excel Report

The scanner generates a date-stamped Excel report (`3_mov_DD-MM-YYYY.xlsx`).

**1. Top Stocks**

Ranked stock list containing:
- Rank, Symbol, Company Name and Industry
- 3-Candle and 5-Candle Returns
- Volume Expansion
- Relative Strength vs NIFTY 50
- Average, Median and Standard Deviation

**2. Industry Summary**

Industry-wise performance analysis containing:
- Number of stocks and percentage of the Top List
- Average, maximum and minimum 3-candle returns
- Average volume expansion
- Average relative strength vs NIFTY 50

Industries are sorted by average 3-candle return.

**3. Processing Summary**

Reports input files, total rows, unique stocks, processed and failed stocks, and the configuration used.

**4. Failed Stocks**

Lists failed downloads and stocks with insufficient historical data, along with failure reasons.

## Getting Started

### 1. Open Google Colab

Click the **Open in Colab** badge above.

### 2. Prepare Input Files

Upload all 34 sector/industry index CSV files from `input_files/` when prompted.

**Important – Refresh the data before running:**

The CSV files included in this repository were downloaded on **14 August 2026**. They represent a historical snapshot and may no longer reflect the latest index constituents.

Download the latest constituent files from the official [Nifty Indices – Sectoral Indices](https://www.niftyindices.com/indices/equity/sectoral-indices) page and replace the older files before running the scanner.

Index constituents can change over time, so refreshing these files helps ensure that newly added stocks and updated memberships are included.

### 3. Install Dependencies

Run the installation cell in the notebook. Required Python libraries are also listed in `requirements.txt`.

### 4. Run the Notebook

Execute all cells in sequence.

**Recommended execution time: After 6:00 PM IST on trading days.**

The scanner uses Yahoo Finance daily data. Running after market close gives Yahoo Finance time to publish the latest daily candles. However, updates can be delayed.

Check the data freshness information in the report before treating the scan as current. If the latest trading day's data is unavailable, run it again after the data has updated.

### 5. Download the Report

Once execution completes, download the generated Excel report from Colab.

## Configuration

Scanner parameters can be adjusted in the configuration block:

- `RETURN_LOOKBACK_1` / `RETURN_LOOKBACK_2`
- `VOLUME_LOOKBACK_SHORT` / `VOLUME_LOOKBACK_LONG`
- `RS_LOOKBACK`
- `TOP_N`
- `NIFTY50_TICKER`

## Data Quality & Limitations

- Individual stock download failures are handled without stopping the entire scan.
- Stocks with insufficient historical candles are skipped and logged.
- Yahoo Finance data may have delays, missing candles or stale prices, particularly for thinly traded securities.
- Sector constituent CSV files require periodic manual updates.
- Google Colab storage is temporary. Download generated reports and logs before ending the session.

## Roadmap

- Forward-return analysis (3/5/10/20 trading days).
- Hit rate and expectancy analysis.
- Decile and correlation analysis.
- Market-regime analysis.

No profitability claims are made. Strategy performance requires further historical testing and validation.

## Disclaimer

This project is for educational and quantitative research purposes only. It is not investment advice or a recommendation to buy or sell any security.

The included Excel workbook is an **example of the report format for visual reference only**. It should not be interpreted as a current market scan, verified trading signal or stock recommendation. Always perform your own research before making investment decisions.

Market data is sourced from Yahoo Finance, and index constituent files are sourced from Nifty Indices.
