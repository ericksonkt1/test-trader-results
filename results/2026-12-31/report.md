# Strategist report — 2026-12-31

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-30, 992 tickers with usable history, earnings dates for 992
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 831, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-16 · Out-of-sample: 2024-04-17 → 2026-12-30
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 14/25 | 0.34 | 0.47 | 136 | +0.05 | FAIL |
| 2 | volume_breakout | 10/25 | -0.07 | 0.22 | 514 | -0.01 | FAIL |
| 3 | pullback_regime | 10/25 | -0.21 | 0.15 | 734 | -0.01 | FAIL |
| 4 | pullback_reversion | 9/25 | -0.32 | 0.12 | 850 | -0.02 | FAIL |
| 5 | earnings_drift | 9/25 | -1.04 | 0.01 | 284 | -0.13 | FAIL |

## insider_cluster — FAIL (14/25)

**Thesis:** Several officers/directors buying their own stock on the open market within days signals undervaluation; thinly covered small caps price it in slowly.
**Who's on the other side:** Sellers without the insiders' information; analysts slow to notice.

**Rules:** ENTRY: on a Form 4 filing date, >= 2 distinct Directors/Officers have filed open-market buys in the last 10 days totalling >= $100,000 (first crossing) -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"min_insiders": 2, "window_days": 10, "min_value": 100000, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -4.1% | +5.6% | +1.2% |
| Sharpe | -0.05 | 0.34 | 0.10 |
| Max drawdown | -16.4% | -7.5% | -13.3% |
| Trades | 266 | 136 | 136 |
| Win rate | 42% | 45% | 35% |
| Avg R (after costs) | -0.01 | +0.05 | +0.02 |
| Profit factor | 0.93 | 1.18 | 1.04 |

**Walk-forward:** 11 windows, Sharpe 0.07, return +1.2%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -5.8%, 95th-percentile -11.9%, worst -19.2%.
**Deflated Sharpe:** 0.47 probability the edge is real after 22 trials.
**2020:** return -7.9%, max DD -15.6%, 68 trades (in-sample).
**2022:** return -1.1%, max DD -5.6%, 49 trades (in-sample).
**Market condition that breaks it:** downtrend/low-vol

Score: OOS Sharpe 2 · Deflated Sharpe 1 · Max DD 5 · Trade count 4 · Edge after costs 2 = **14/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge more than halves with worse fills/timing.
- 2020: return -7.9%, max drawdown -15.6%.
- 2022: return -1.1%, max drawdown -5.6%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.47 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/low-vol (avg R -0.53).

## volume_breakout — FAIL (10/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 50-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 50, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -18.6% | -7.8% | -19.4% |
| Sharpe | -0.05 | -0.07 | -0.33 |
| Max drawdown | -51.9% | -27.3% | -31.3% |
| Trades | 941 | 514 | 513 |
| Win rate | 45% | 43% | 41% |
| Avg R (after costs) | -0.01 | -0.01 | -0.05 |
| Profit factor | 0.94 | 0.96 | 0.90 |

**Walk-forward:** 11 windows, Sharpe -0.47, return -54.5%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -23.4%, 95th-percentile -40.6%, worst -55.4%.
**Deflated Sharpe:** 0.22 probability the edge is real after 22 trials.
**2020:** return -16.7%, max DD -28.9%, 179 trades (in-sample).
**2022:** return -32.8%, max DD -33.8%, 168 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -16.7%, max drawdown -28.9%.
- 2022: return -32.8%, max drawdown -33.8%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.22 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.27).

## pullback_regime — FAIL (10/25)

**Thesis:** Same 2-day selloff reversion in uptrending stocks, but only while the small-cap market (IJR) is above its 200-day SMA; dips in a falling market keep falling.
**Who's on the other side:** Panic sellers and stop-loss cascades in an otherwise healthy market.

**Rules:** ENTRY: IJR close > IJR 200SMA and close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -26.5% | -8.5% | -46.5% |
| Sharpe | -0.52 | -0.21 | -1.62 |
| Max drawdown | -29.5% | -22.2% | -46.6% |
| Trades | 917 | 734 | 764 |
| Win rate | 59% | 59% | 53% |
| Avg R (after costs) | -0.03 | -0.01 | -0.09 |
| Profit factor | 0.82 | 0.93 | 0.63 |

**Walk-forward:** 11 windows, Sharpe -0.18, return -13.4%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -18.0%, 95th-percentile -31.0%, worst -42.4%.
**Deflated Sharpe:** 0.15 probability the edge is real after 22 trials.
**2020:** return -5.8%, max DD -19.4%, 174 trades (in-sample).
**2022:** return -11.4%, max DD -12.6%, 49 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 82% of out-of-sample days.
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -5.8%, max drawdown -19.4%.
- 2022: return -11.4%, max drawdown -12.6%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.15 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.20).

## pullback_reversion — FAIL (9/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -26.4% | -12.9% | -54.4% |
| Sharpe | -0.37 | -0.32 | -1.92 |
| Max drawdown | -33.0% | -31.8% | -55.5% |
| Trades | 1406 | 850 | 890 |
| Win rate | 60% | 58% | 52% |
| Avg R (after costs) | -0.02 | -0.02 | -0.10 |
| Profit factor | 0.89 | 0.91 | 0.59 |

**Walk-forward:** 11 windows, Sharpe -0.36, return -27.2%, 55% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -20.7%, 95th-percentile -34.3%, worst -47.5%.
**Deflated Sharpe:** 0.12 probability the edge is real after 22 trials.
**2020:** return -7.2%, max DD -27.6%, 251 trades (in-sample).
**2022:** return -16.1%, max DD -19.5%, 230 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -7.2%, max drawdown -27.6%.
- 2022: return -16.1%, max drawdown -19.5%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.12 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.09).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -17.9% | -30.1% | -25.9% |
| Sharpe | -0.27 | -1.04 | -0.80 |
| Max drawdown | -30.4% | -36.1% | -34.8% |
| Trades | 424 | 284 | 251 |
| Win rate | 47% | 41% | 42% |
| Avg R (after costs) | -0.05 | -0.13 | -0.11 |
| Profit factor | 0.87 | 0.73 | 0.73 |

**Walk-forward:** 11 windows, Sharpe -0.32, return -19.1%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -33.3%, 95th-percentile -46.0%, worst -54.0%.
**Deflated Sharpe:** 0.01 probability the edge is real after 22 trials.
**2020:** return -20.5%, max DD -22.0%, 78 trades (in-sample).
**2022:** return +5.7%, max DD -10.7%, 79 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -20.5%, max drawdown -22.0%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.01 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.21).
