# 💹 Stock Portfolio Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![pandas](https://img.shields.io/badge/pandas-1.5+-green?logo=pandas)
![NumPy](https://img.shields.io/badge/numpy-1.23+-orange?logo=numpy)
![Matplotlib](https://img.shields.io/badge/matplotlib-3.7+-blue?logo=matplotlib)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-yellow?logo=scikitlearn)
![AlphaVantage](https://img.shields.io/badge/alpha--vantage-API-lightgrey?logo=alphavantage)
![Status](https://img.shields.io/badge/status-in%20progress-yellow)

---

## 🧭 Project Overview

This project performs an end-to-end **stock portfolio analysis** using Python and the [Alpha Vantage API](https://www.alphavantage.co/).  

### 🎯 Goals
- Robust data fetching using **API keys stored in `.env`**, with retries and local caching.  
- Data alignment across trading calendars with consistent time series for all assets.  
- Performance comparison between **portfolio vs benchmark**.  
- Simple **forecasting models** (Linear Regression & SVM) to predict future prices.  
- Clear, publication-ready plots for visual insights.

---

## ⚙️ Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/FerFilho23/Stock-Portfolio-Analysis.git
cd stock-portfolio-analysis
pip install -r requirements.txt
```

## 🗂️ Repository Structure
```
📁 stock-portfolio-analysis/
│
├── 📘 stock-portfolio-analysis.ipynb     # Main notebook with the analysis
├── 📄 requirements.txt                   # Required dependencies
├── 📊 data/                              # Folder for saved datasets
│   ├── portfolio.xlsx                    # Portfolio spreedsheat with stock 
│   └── data_cached                       # Cached stock data from AlphaVantage
├── 📈 figures/                           # Saved visualizations
└── README.md                             # Project documentation
```

## 🧮 Data Sources

- Alpha Vantage API — used to fetch daily stock prices and benchmark data.

- Portfolio file (Excel/CSV) — contains the user's initial investments: stocks (ticker) and initial_investment.

## 📊 Results and Evaluation
### 1. Stock Closing Prices Overview

The dataset covers over a decade of stock history, including leading Brazilian equities and the IBOVESPA benchmark.
This visualization below highlights how each asset behaved over time, revealing periods of growth, volatility, and crisis.

- VALE3 and BOVA11 show strong upward trends post-2016.

- ITUB4 maintains moderate growth with lower volatility.

- ABEV3 and BBDC3 remains relatively stable but underperforms compared to other stocks.

![Stock Prices](./figures/stock_prices.png)

### 2. Portfolio Performance vs Benchmark

The chart below compares the portfolio’s cumulative performance against the IBOVESPA (BOVA11) benchmark:

![Portfolio Performance](./figures/portfolio_performance.png)


The portfolio underperforms the index, largely due to heavier allocation in conservative or underperforming assets (ABEV3, BBDC3).

IBOV (orange) delivers stronger long-term growth and recovery after market downturns.

Despite lower performance, the portfolio demonstrates reduced volatility, a desirable property for risk-averse investors.

### 3. Stock Price Forecasting (Machine Learning)

To evaluate predictive capabilities, Linear Regression and Support Vector Regression (SVR) models were trained to forecast VALE3 prices 30 days ahead.

Linear Regression captured short-term linear trends accurately.

SVM (RBF kernel) adapted better to subtle non-linear variations.

Example model confidence scores:

- SVM Confidence:  0.9227649276087183
- Linear Regression Confidence:  0.9284474206611338

Both models indicate reliable short-term forecasting power, though longer horizons would require more robust features and training.

![Stock Prediction](./figures/stock_prediction.png)

## 🚀 Future Work

🔹 Interactive Dashboard: Build a Streamlit or Dash app to visualize portfolio and forecasts.

🔹 Enhanced Forecasting: Incorporate more ML models (e.g., Random Forest, LSTM) for better accuracy.

🔹 Automated Updates: Schedule data refresh and report generation (Airflow or cron jobs).

🔹 Portfolio Optimization: Apply modern portfolio theory (MPT) to rebalance weights.