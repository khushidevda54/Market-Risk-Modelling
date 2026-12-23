# Market-Risk-Modelling
Volatility, Value at Risk and stress testing for a four-asset Indian portfolio using Python.

Measures the risk of a ₹10,00,000 portfolio split equally between Nifty 50, Reliance, HDFC Bank and a Gold ETF, using 4 years of daily data (Dec 2022 to Dec 2026).

| Measure | Result |
|---|---|
| 1-day historical VaR (95%) | 1.26% (₹12,618) |
| 1-day historical VaR (99%) | 2.13% (₹21,309) |
| Stress test: equity crash | -₹1,12,500 |
| Stress test: bank fall, gold up | -₹5,000 |

## Tools
Python, yfinance, pandas, NumPy, Matplotlib, Seaborn

## How to run
Open the notebook in Google Colab and run all cells. Results change with the download date.
