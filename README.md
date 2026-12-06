# Market Risk: VaR, Expected Shortfall and Backtesting

Comparing five Value at Risk models on a $1M multi-asset portfolio over ten years, and testing whether they work.

## Portfolio and data
Equal-weighted portfolio of SPY (US equities), EFA (international equities), TLT (US Treasuries), GLD (gold) and JPM (JPMorgan Chase). Daily prices 2015–2025 from Yahoo Finance via `yfinance`.

## Methods
- **99% 1-day VaR and Expected Shortfall**, rolling 250-day window: historical, parametric (normal), Monte Carlo (5,000 simulations), EWMA (λ = 0.94, RiskMetrics) and Filtered Historical Simulation
- **Backtesting:** Kupiec test (number of breaches), Christoffersen test (clustering of breaches) and the Basel traffic-light test

![Returns vs VaR](var_chart.png)

## Results
| Model | Breaches (25 expected) | Kupiec | Christoffersen | Avg VaR |
|---|---|---|---|---|
| Historical | 34 | Pass | Fail | 1.94% |
| Parametric | 48 | Fail | Fail | 1.56% |
| Monte Carlo | 49 | Fail | Fail | 1.55% |
| EWMA | 49 | Fail | Fail | 1.50% |
| **Filtered Historical Simulation** | **34** | **Pass** | Fail | 1.92% |

## Key findings
- **Fat tails:** normal-based models breach about twice as often as a 99% VaR should. Historical Expected Shortfall is ~60% above parametric ES.
- **Clustering:** breaches bunch in stress periods (Feb 2018, COVID 2020, the 2022 rate shock, when stocks and bonds fell together).
- **FHS is the best balance:** correct breach count and less clustering than historical VaR, at similar capital.
- **Short windows hide risk:** every model is Green on the Basel traffic light for the latest 250 days, despite failing over the full decade.
- **Limits:** no model removes clustering entirely, because overnight shocks can't be predicted from past data. VaR should be paired with stress testing.

## Tools
Python, pandas, NumPy, SciPy, matplotlib, yfinance, Jupyter

## About
Built by Malar Vizhi Kamalakannan, operations analyst in UK banking. Portfolio: [malark-11.github.io](https://malark-11.github.io)