# Sachin Kumar

**Quantitative Research | Systematic Trading | Market Microstructure & Risk**  
*Quant Researcher Intern @ TLK Industries (Aug 2026 – Nov 2026)*  
*B.S. in Data Science and Applications, Indian Institute of Technology Madras ('27)*  

[LinkedIn](https://www.linkedin.com/in/sachin-kumar-6b5609257/) • [Email](mailto:sachinkumar2310235@gmail.com) • [Institutional Email](mailto:23f1000345@ds.study.iitm.ac.in)

---

## 🔬 Research & Working Papers
**[The Complexity Trap](https://github.com/sachin23-an/the-complexity-trap)**  
*Independent Working Paper · July 2026*  
Introduced the **Complexity Penalty** metric ($\text{Gross Sharpe} - \text{Net Sharpe}$) to quantify transaction-cost erosion across six systematic strategies on NIFTY 50 over 5 years.  
* **Key Finding:** SMA Crossover tolerated a break-even transaction cost up to **5.977%** per trade vs. **0.490%** for XGBoost — a **12.2× cost-robustness gap** despite XGBoost’s higher raw directional accuracy (56.7% vs. 47.9%).

---

## 🚀 Flagship Quantitative Projects

| Project | Core Domain & Stack | Hard Out-of-Sample Results / Methodology |
| :--- | :--- | :--- |
| **[Latency-to-Execution](https://github.com/sachin23-an/latency-to-execution)** | Microstructure & Latency<br>`Python, NumPy, Numba` | Event-driven order-book replay with queue-aware fill model on **24.3M quote updates** (Binance BTCUSDT perpetuals). 1s signal OOS rank IC was 0.47 (0.45 frozen hold-out); edge decayed from 0.31 to 0.20 bps at 500ms latency. Passed 5-check look-ahead audit and 9 engine tests. |
| **[The Complexity Trap](https://github.com/sachin23-an/the-complexity-trap)** | Cost Sensitivity & Alpha<br>`Python, ML, Time-Series` | Quantified cost erosion across 6 systematic strategies. Isolated model complexity trade-offs against real-world turnover and fee drag on 5-year equity panel. |
| **[Statistical Pairs Trading](https://github.com/sachin23-an/pairs-trading-cointegration)** | Statistical Arbitrage<br>`Python, Statsmodels` | Engle-Granger cointegration testing, OLS hedge-ratio estimation, and rolling z-score mean reversion on HDFC/ICICI. Enforced strict 60/40 walk-forward split (frozen test); **0.58 OOS Sharpe** across 57 trades net of costs. |
| **[Multi-Method VaR & Stress Testing](https://github.com/sachin23-an/multi-method-var-stress-testing)** | Quantitative Risk<br>`Python, NumPy, SciPy` | Multi-asset VaR/CVaR across Historical, Parametric, Monte Carlo, and Cornish-Fisher. Validated calibration with **Kupiec exceedance backtest** (84 observed vs ~73 expected breaches over 1,460 OOS days); stress-tested against 2020 COVID crash and 2022 selloff. |
| **[Quant Kaggle Research](https://github.com/sachin23-an/quant-kaggle-research)** | Cross-Sectional Alpha<br>`Polars, LightGBM` | Benchmarking systematic alpha and auction microstructure (Optiver Closing Auction, Jane Street). Purged group time-series CV grouped by `date_id`, 5-check zero-leakage audit, and cross-sectional market-neutralized signals. |

---

## 🛠️ Additional Quantitative Toolkits

* **[adaptive-option-regime-ml](https://github.com/sachin23-an/adaptive-option-regime-ml)**: Machine learning regime filter for weekly options strategies with walk-forward validation.
* **[options-pricer-greeks-iv-solver](https://github.com/sachin23-an/options-pricer-greeks-iv-solver)**: Vectorized Black-Scholes pricing engine, analytic Greeks, and Newton-Raphson implied volatility solver from scratch.
* **[backtesting-engine](https://github.com/sachin23-an/backtesting-engine)**: Custom vectorized backtester with Monte Carlo equity-curve drawdown simulations.
* **[nifty50-time-series-arima-garch](https://github.com/sachin23-an/nifty50-time-series-arima-garch)**: Econometric time-series modeling with ADF/KPSS stationarity testing and GARCH volatility clustering.

---

## 💻 Technical Stack
* **Languages:** Python (NumPy, Numba, SciPy, Pandas, Polars), C++, SQL, Bash
* **Quant & ML:** Statsmodels, Scikit-learn, LightGBM, XGBoost
* **Microstructure & Risk:** L2/L3 Order Book Replay, Order Flow Imbalance (OFI), Micro-price, Queue Position Modeling, VaR/CVaR, Kupiec LR Test, Purged Group Walk-Forward Splits

---

## 🏆 Experience & Achievements
* **Quant Researcher Intern**, TLK Industries Private Limited (*Aug 2026 – Nov 2026*)
  * Developed walk-forward systematic trading strategies and alpha signals in Python/C++ with transaction-cost modeling.
* **First Place in Mathematics**, IIT Madras Paradox 2023
* **B.S. in Data Science and Applications**, Indian Institute of Technology Madras (*2023 – 2027*)
* **Founder & Secretary**, Boundless Travel Society (*Scaled community to 4,000+ members*)

---

*Open to Quantitative Research (QR), Systematic Trading (QT), and Market Risk opportunities.*
