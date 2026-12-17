# Strategist report — 2026-12-17

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-16, 990 tickers with usable history, earnings dates for 990
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 828, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-08 · Out-of-sample: 2024-04-09 → 2026-12-16
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 14/25 | 0.36 | 0.47 | 135 | +0.05 | FAIL |
| 2 | pullback_regime | 10/25 | -0.41 | 0.09 | 754 | -0.02 | FAIL |
| 3 | volume_breakout | 9/25 | -0.72 | 0.03 | 519 | -0.08 | FAIL |
| 4 | pullback_reversion | 9/25 | -0.76 | 0.03 | 947 | -0.03 | FAIL |
| 5 | earnings_drift | 9/25 | -1.05 | 0.01 | 284 | -0.13 | FAIL |

## insider_cluster — FAIL (14/25)

**Thesis:** Several officers/directors buying their own stock on the open market within days signals undervaluation; thinly covered small caps price it in slowly.
**Who's on the other side:** Sellers without the insiders' information; analysts slow to notice.

**Rules:** ENTRY: on a Form 4 filing date, >= 2 distinct Directors/Officers have filed open-market buys in the last 10 days totalling >= $100,000 (first crossing) -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"min_insiders": 2, "window_days": 10, "min_value": 100000, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -4.8% | +6.0% | -0.1% |
| Sharpe | -0.07 | 0.36 | 0.03 |
| Max drawdown | -16.4% | -7.2% | -13.3% |
| Trades | 264 | 135 | 136 |
| Win rate | 42% | 45% | 35% |
| Avg R (after costs) | -0.01 | +0.05 | +0.02 |
| Profit factor | 0.92 | 1.19 | 1.04 |

**Walk-forward:** 11 windows, Sharpe 0.04, return +0.4%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -5.9%, 95th-percentile -11.4%, worst -16.3%.
**Deflated Sharpe:** 0.47 probability the edge is real after 22 trials.
**2020:** return -8.1%, max DD -15.7%, 68 trades (in-sample).
**2022:** return -1.1%, max DD -5.5%, 49 trades (in-sample).
**Market condition that breaks it:** downtrend/low-vol

Score: OOS Sharpe 2 · Deflated Sharpe 1 · Max DD 5 · Trade count 4 · Edge after costs 2 = **14/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge more than halves with worse fills/timing.
- 2020: return -8.1%, max drawdown -15.7%.
- 2022: return -1.1%, max drawdown -5.5%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.47 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/low-vol (avg R -0.53).

## pullback_regime — FAIL (10/25)

**Thesis:** Same 2-day selloff reversion in uptrending stocks, but only while the small-cap market (IJR) is above its 200-day SMA; dips in a falling market keep falling.
**Who's on the other side:** Panic sellers and stop-loss cascades in an otherwise healthy market.

**Rules:** ENTRY: IJR close > IJR 200SMA and close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -22.9% | -14.5% | -49.5% |
| Sharpe | -0.44 | -0.41 | -1.76 |
| Max drawdown | -30.6% | -25.7% | -49.5% |
| Trades | 906 | 754 | 778 |
| Win rate | 59% | 58% | 53% |
| Avg R (after costs) | -0.03 | -0.02 | -0.09 |
| Profit factor | 0.83 | 0.90 | 0.61 |

**Walk-forward:** 11 windows, Sharpe -0.29, return -18.7%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -21.0%, 95th-percentile -35.4%, worst -44.4%.
**Deflated Sharpe:** 0.09 probability the edge is real after 22 trials.
**2020:** return -7.9%, max DD -20.7%, 172 trades (in-sample).
**2022:** return -10.4%, max DD -11.6%, 49 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 83% of out-of-sample days.
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -7.9%, max drawdown -20.7%.
- 2022: return -10.4%, max drawdown -11.6%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.09 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.20).

## volume_breakout — FAIL (9/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 20-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 20, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -13.9% | -33.8% | -33.1% |
| Sharpe | 0.01 | -0.72 | -0.72 |
| Max drawdown | -51.9% | -35.8% | -41.7% |
| Trades | 957 | 519 | 526 |
| Win rate | 45% | 42% | 38% |
| Avg R (after costs) | -0.00 | -0.08 | -0.08 |
| Profit factor | 0.95 | 0.81 | 0.83 |

**Walk-forward:** 11 windows, Sharpe -0.47, return -54.9%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -37.1%, 95th-percentile -53.6%, worst -66.6%.
**Deflated Sharpe:** 0.03 probability the edge is real after 22 trials.
**2020:** return -20.3%, max DD -31.2%, 185 trades (in-sample).
**2022:** return -29.5%, max DD -31.8%, 178 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -20.3%, max drawdown -31.2%.
- 2022: return -29.5%, max drawdown -31.8%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.03 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.29).

## pullback_reversion — FAIL (9/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 5 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 5, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -25.7% | -25.7% | -58.0% |
| Sharpe | -0.36 | -0.76 | -2.13 |
| Max drawdown | -33.9% | -35.0% | -58.1% |
| Trades | 1518 | 947 | 991 |
| Win rate | 58% | 56% | 51% |
| Avg R (after costs) | -0.02 | -0.03 | -0.09 |
| Profit factor | 0.89 | 0.85 | 0.59 |

**Walk-forward:** 11 windows, Sharpe -0.44, return -31.1%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -28.7%, 95th-percentile -42.0%, worst -60.7%.
**Deflated Sharpe:** 0.03 probability the edge is real after 22 trials.
**2020:** return -7.5%, max DD -28.6%, 265 trades (in-sample).
**2022:** return -17.3%, max DD -20.9%, 246 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -7.5%, max drawdown -28.6%.
- 2022: return -17.3%, max drawdown -20.9%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.03 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.10).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -17.6% | -30.4% | -25.1% |
| Sharpe | -0.26 | -1.05 | -0.77 |
| Max drawdown | -28.5% | -36.0% | -33.5% |
| Trades | 427 | 284 | 252 |
| Win rate | 47% | 41% | 42% |
| Avg R (after costs) | -0.04 | -0.13 | -0.11 |
| Profit factor | 0.87 | 0.73 | 0.74 |

**Walk-forward:** 11 windows, Sharpe -0.39, return -23.1%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -33.5%, 95th-percentile -46.4%, worst -59.0%.
**Deflated Sharpe:** 0.01 probability the edge is real after 22 trials.
**2020:** return -19.5%, max DD -21.1%, 77 trades (in-sample).
**2022:** return +5.4%, max DD -9.6%, 80 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -19.5%, max drawdown -21.1%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.01 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.22).
