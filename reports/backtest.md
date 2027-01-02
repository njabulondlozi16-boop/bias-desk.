# Backtest - swing signals (2027-01-02 15:53 SAST)

Train 2017-09-11 to 2022-12-31 | Test 2023-01-01 to 2027-01-02 | costs included | 132 settings tried in total

| Signal | Markets (picked on train) | Status | Train trades / PF | **Test trades / win % / avg R / PF** | Walk-fwd PF | Test avg trade | Just holding | **Edge** | p (adj.) |
|---|---|---|---|---|---|---|---|---|---|
| 52-week-high breakout with volume | ETF | **research** | 154 / 1.18 | 113 / 48% / 0.205 / **1.39** | 1.17 | 0.44% | 1.15% | **-0.71%** | 0.3687 |
| Pullback to the 50-day in an uptrend | ETF, US | **research** | 737 / 1.53 | 575 / 43% / -0.068 / **0.87** | 1.0 | 0.34% | 1.62% | **-1.28%** | 1.0 |
| Big gap up that holds (earnings-style drift) | US | **research** | 155 / 1.79 | 163 / 30% / 0.297 / **1.33** | 1.58 | 1.96% | 1.87% | **0.09%** | 0.62 |
| Big gap down that holds (short) | US, JSE | **research** | 119 / 0.86 | 136 / 26% / -0.421 / **0.51** | 0.51 | -1.2% | -1.08% | **-0.12%** | 1.0 |
| 52-week-low breakdown (short / avoid) | JSE | **research** | 104 / 1.3 | 79 / 34% / -0.302 / **0.45** | 0.75 | -3.64% | -1.32% | **-2.32%** | 1.0 |
| Sector rotation (top 3 sector ETFs each month) | ETF | **research** | 180 / 1.42 | 138 / 54% / 0.099 / **1.28** | None | 0.49% | None% | **-0.97%** | 1.0 |

Gate to go live: test profit factor >= 1.3, >= 50 test trades, adjusted p < 0.05.

- Share results are survivor-biased: free data only has companies that still exist today.
- Gap drift uses any big gap on heavy volume - free data has no earnings dates or analyst forecasts.
- Insider buying and your own FRVP setups are not tested yet (need SEC filings / intraday data).
