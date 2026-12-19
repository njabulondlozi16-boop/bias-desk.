# Backtest - swing signals (2026-12-19 14:28 SAST)

Train 2017-08-28 to 2022-12-31 | Test 2023-01-01 to 2026-12-19 | costs included | 132 settings tried in total

| Signal | Markets (picked on train) | Status | Train trades / PF | **Test trades / win % / avg R / PF** | Walk-fwd PF | Test avg trade | Just holding | **Edge** | p (adj.) |
|---|---|---|---|---|---|---|---|---|---|
| 52-week-high breakout with volume | ETF, US | **research** | 830 / 1.15 | 604 / 47% / 0.069 / **1.15** | 1.2 | 0.72% | 1.81% | **-1.09%** | 0.3637 |
| Pullback to the 50-day in an uptrend | ETF, US | **research** | 739 / 1.52 | 572 / 43% / -0.064 / **0.88** | 1.0 | 0.35% | 1.66% | **-1.31%** | 1.0 |
| Big gap up that holds (earnings-style drift) | US | **research** | 155 / 1.79 | 163 / 30% / 0.297 / **1.33** | 1.5 | 1.96% | 1.91% | **0.05%** | 0.62 |
| Big gap down that holds (short) | US, JSE | **research** | 119 / 0.86 | 135 / 27% / -0.416 / **0.51** | 0.49 | -1.17% | -1.07% | **-0.1%** | 1.0 |
| 52-week-low breakdown (short / avoid) | JSE | **research** | 105 / 1.29 | 78 / 35% / -0.29 / **0.47** | 0.78 | -3.62% | -1.31% | **-2.31%** | 1.0 |
| Sector rotation (top 3 sector ETFs each month) | ETF | **research** | 183 / 1.47 | 138 / 54% / 0.099 / **1.28** | None | 0.49% | None% | **-0.97%** | 1.0 |

Gate to go live: test profit factor >= 1.3, >= 50 test trades, adjusted p < 0.05.

- Share results are survivor-biased: free data only has companies that still exist today.
- Gap drift uses any big gap on heavy volume - free data has no earnings dates or analyst forecasts.
- Insider buying and your own FRVP setups are not tested yet (need SEC filings / intraday data).
