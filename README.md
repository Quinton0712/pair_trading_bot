# Pairs Trading: Mastercard vs. Visa and Home Depot vs. Lowe's

When two similar stocks drift unusually far apart, can you make money betting they come back together? I built the strategy on 2020–2023 prices, then tested the same rules on 2024–2026.

![Cumulative return after costs](results.png)

**Results after trading costs**

| Pair | 2020–2023 (build) | 2024–2026 (test) | Test Sharpe |
|---|---|---|---|
| MA/V | +6.4% | +6.7% | 0.27 |
| HD/LOW | -4.5% | -1.6% | -0.06 |

Returns are totals for the whole period, per dollar on each side.

**Findings**
- Only MA/V was profitable, and the gain is too small to rule out luck.
- Most trades won, but the losers lasted much longer.
- In the losing trades, the 60-day average moved to meet the gap instead of the gap closing.

**Rules**
1. Measure the gap between the two log prices, and how unusual it is compared with the last 60 days (z-score).
2. At a z-score of 1.5 or more, short the expensive stock and buy the cheap one. At -1.5 or less, do the reverse.
3. Close both when the z-score returns to 0.
4. Use the previous day's signal, and pay 0.1% each time a trade opens or closes.

**Limits:** I chose the pairs partly from recent data, and short-borrowing fees aren't included.

**Next:** automate it with paper trading through the Alpaca API.

**Run it:** `pip install -r requirements.txt`, then open `pair_trade_notebook.ipynb`. Prices download from Yahoo Finance through yfinance.

**Tools:** Python, pandas, NumPy, matplotlib
