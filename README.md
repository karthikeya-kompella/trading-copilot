# Trading Copilot 📈

An AI decision-support system for stock trading that goes beyond price
prediction: it detects **market regimes**, flags **anomalies**, mines hidden
**indicator patterns** and writes a plain-English trading report.

Built and validated on US equities (AAPL, TSLA, MSFT, GOOGL). Indian market
(NSE) support is the next milestone — see [Roadmap](#roadmap).

---

## What It Does

Most trading-signal projects stop at "train a model, print BUY/SELL". Trading
Copilot combines supervised learning, unsupervised pattern discovery and
anomaly detection into one pipeline whose output reads like a morning note
from a research analyst.

### Example output

```
═══════════════════════════════════════════════════════
   MARKET ANALYSIS REPORT — AAPL
   Date  : 2026-05-15
   Price : $300.23
═══════════════════════════════════════════════════════

📊 TODAY'S PRICE BEHAVIOUR
  Close Price    : $300.23
  Daily Return   : -1.2%  → Strong down day
  Volume Ratio   : 1.8x normal  → Above average volume — confirms price move

📉 TECHNICAL INDICATOR READINGS
  RSI  : 88.4  →  OVERBOUGHT — stock has risen too fast. Pullback likely.
  MACD : 9.52  →  Bullish but momentum is fading. Watch closely.

🏛️  MARKET REGIME ANALYSIS
  Current Regime : ⚠️ Volatile Confusion
  What to do     : Be very cautious. Reduce position size. Wait for clarity.

🔍 ANOMALY DETECTION
  ✓ Today is a NORMAL day — no anomaly detected.

✓ Both models AGREE — strong signal: SELL ✗
```

## Pipeline

| Step | What happens |
|---|---|
| 1. Data collection | Daily OHLCV prices for several tickers via `yfinance`, stored in SQLite |
| 2. EDA | Return distributions, volatility trends, correlation heatmaps, candlestick charts |
| 3. Feature engineering | RSI, MACD, Bollinger Bands, 7/21/50-day moving averages, momentum, lag features, volume ratios (23 features) |
| 4. Classification | Random Forest + XGBoost predicting BUY / HOLD / SELL, with SMOTE for class imbalance |
| 5. Market intelligence | KMeans regimes (Bull Momentum, Bear Pressure, Sideways Calm, Volatile Confusion); Isolation Forest + DBSCAN anomalies; Apriori rules for indicator combinations that precede BUY/SELL |
| 6. Reporting | One human-readable report combining every signal |
| 7. Dashboard | Power BI layer (in progress) |

## Tech Stack

| Category | Tools |
|---|---|
| Data & storage | Python, Pandas, NumPy, yfinance, SQLAlchemy, SQLite |
| Visualisation | Matplotlib, Seaborn, mplfinance |
| Machine learning | scikit-learn (Random Forest, KMeans, Isolation Forest, DBSCAN, PCA), XGBoost |
| Class imbalance | SMOTE (imbalanced-learn) |
| Pattern mining | mlxtend (Apriori, association rules) |
| Dashboard (in progress) | Power BI |

## Results

- 2,700+ trading days across 4 tickers (2020–2026)
- 23 technical-indicator features per prediction
- 3-class BUY / HOLD / SELL accuracy: **Random Forest ~43%**, **XGBoost ~49%**

> **Honest note:** HOLD dominates the labels (~74% of days), so raw accuracy
> isn't the most meaningful metric. The models are currently better at giving
> risk context (regime + anomalies) than at precise directional calls.
> Improving BUY/SELL precision through better labelling thresholds and more
> features is ongoing work.

## Getting Started

```bash
git clone https://github.com/karthikeya-kompella/trading-copilot.git
cd trading-copilot
pip install pandas numpy yfinance sqlalchemy matplotlib seaborn mplfinance \
            scikit-learn xgboost imbalanced-learn mlxtend jupyter
jupyter notebook stocks.ipynb
```

Run the cells top to bottom; the data is downloaded on the first run.

## Roadmap

- [ ] Power BI dashboard for interactive signal exploration
- [ ] Indian equities (NSE/BSE) via yfinance `.NS` tickers
- [ ] Better BUY/SELL precision (less HOLD bias)
- [ ] Backtesting module to simulate strategy P&L
- [ ] Live data refresh instead of a static historical pull

## Disclaimer

For learning and research only — not financial advice.

## Author

**Karthikeya Kompella** — [GitHub](https://github.com/karthikeya-kompella) ·
[LinkedIn](https://www.linkedin.com/in/karthikeyakompella/)
