# Stock Market Prediction System

# Overview
A machine learning-based stock price prediction system that forecasts the next 5-minute closing price for any stock (US & Indian markets) with confidence intervals and trading signals.

# Key Features
- 45+ Technical Features: Lags (5-60 min), RSI, volatility, gradient, candlestick patterns (Doji, Hammer)
- Advanced Quant Features: Fourier Transform (cycle detection), Markov Chains (state transition), GMM (regime detection), Vector Matching (pattern similarity)
- XGBoost Model with 95% confidence interval (NLL-style)
- Live Prediction for any stock (US + Indian markets)
- BUY/SELL/HOLD trading signals based on expected price movement
- Auto-monitor with alerts every 5 minutes
- Multi-stock Portfolio Tracker with investment simulation

## Model Performance

| Stock | MAE | RMSE |
|-------|-----|------|
| AAPL  | $0.34 | $0.57 |
| TSLA  | $7.11 | $9.63 |
| MSFT  | $0.73 | $1.28 |
| GOOGL | $0.32 | $0.51 |
| NVDA  | $0.24 | $0.61 |

## Tech Stack
- Python (Pandas, NumPy, Scikit-learn, XGBoost)
- yFinance (real-time market data)
- Matplotlib, Seaborn (visualization)
- Fourier Transform, GMM, Markov Chains

## How to Run
1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Open Jupyter Notebook and run all cells
4. Enter stock symbol (e.g., AAPL, TSLA, RELIANCE.NS)
5. View predictions, charts, and trading signals

## Sample Output
- Current Price: $263.85 → Predicted (5 min): $263.43
- Signal: SELL | Confidence: ±$0.29

## Author
Anuj Dubey 
Minor Project- Stock Market Prediction System
