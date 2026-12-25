# S&P 500 Data Quality & Performance Dashboard

A 2-page interactive Power BI dashboard built to validate historical S&P 500 daily trading data (2014–2017, Maven Analytics dataset) and analyze stock performance.

## Key Findings (Page 1: Data Quality)
- **Total Records Checked:** 497,472 daily trading rows
- **Duplicates Removed:** 0
- **Flagged Rows:** 20 (Missing price, Close outside high/low range, High below low)
- **Data Quality Score:** 99.996%

## Tools & Features
- **Power Query:** Data type standardization, duplicate check, and automated custom validation column (`Issue`) that reruns on refresh.
- **DAX Measures:** `Total Rows`, `Duplicates Removed`, `Flagged Rows`, `Quality Score %`, and dynamic `Price Return %`.
- **Interactive Dashboard:** Ticker slicer with search, price trend line chart, trading volume chart, and Top 10 / Bottom 10 return rankings with edited visual interactions.

## Notes
- Historical dataset covering 2014–2017. Price return calculations exclude dividends and may be affected by stock splits.

## Dashboard Preview
![Data Quality Page](page1_data_quality.png)
![Stock Performance Page](page2_stock_performance.png)
