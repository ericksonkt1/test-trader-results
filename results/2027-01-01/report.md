# Strategist report — 2027-01-01

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-31, 992 tickers with usable history, earnings dates for 992
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip", "2027q1_form345.zip"], "tickers": 839, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-17 · Out-of-sample: 2024-04-18 → 2026-12-31
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 14/25 | 0.38 | 0.49 | 138 | +0.06 | FAIL |
| 2 | volume_breakout | 10/25 | -0.08 | 0.22 | 513 | -0.01 | FAIL |
| 3 | pullback_regime | 10/25 | -0.35 | 0.11 | 727 | -0.02 | FAIL |
| 4 | pullback_reversion | 9/25 | -0.43 | 0.09 | 849 | -0.02 | FAIL |
| 5 | earnings_drift | 9/25 | -1.04 | 0.01 | 284 | -0.13 | FAIL |

## insider_cluster — FAIL (14/25)

**Thesis:** Several officers/directors buying their own stock on the open market within days signals undervaluation; thinly covered small caps price it in slowly.
**Who's on the other side:** Sellers without the insiders' information; analysts slow to notice.

**Rules:** ENTRY: on a Form 4 filing date, >= 2 distinct Directors/Officers have filed open-market buys in the last 10 days totalling >= $100,000 (first crossing) -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"min_insiders": 2, "window_days": 10, "min_value": 100000, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -3.9% | +6.6% | +0.9% |
| Sharpe | -0.05 | 0.38 | 0.08 |
| Max drawdown | -16.5% | -6.6% | -13.2% |
| Trades | 268 | 138 | 138 |
| Win rate | 42% | 46% | 35% |
| Avg R (after costs) | -0.01 | +0.06 | +0.01 |
| Profit factor | 0.94 | 1.20 | 1.03 |

**Walk-forward:** 11 windows, Sharpe 0.06, return +1.0%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -5.8%, 95th-percentile -11.8%, worst -18.7%.
**Deflated Sharpe:** 0.49 probability the edge is real after 22 trials.
**2020:** return -8.1%, max DD -15.7%, 68 trades (in-sample).
**2022:** return -1.2%, max DD -5.7%, 49 trades (in-sample).
**Market condition that breaks it:** downtrend/low-vol

Score: OOS Sharpe 2 · Deflated Sharpe 1 · Max DD 5 · Trade count 4 · Edge after costs 2 = **14/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge more than halves with worse fills/timing.
- 2020: return -8.1%, max drawdown -15.7%.
- 2022: return -1.2%, max drawdown -5.7%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.49 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/low-vol (avg R -0.53).

## volume_breakout — FAIL (10/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 50-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 50, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -19.6% | -8.0% | -19.6% |
| Sharpe | -0.06 | -0.08 | -0.34 |
| Max drawdown | -51.8% | -27.2% | -30.7% |
| Trades | 944 | 513 | 514 |
| Win rate | 45% | 44% | 40% |
| Avg R (after costs) | -0.01 | -0.01 | -0.05 |
| Profit factor | 0.95 | 0.95 | 0.90 |

**Walk-forward:** 11 windows, Sharpe -0.38, return -49.3%, 27% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -23.2%, 95th-percentile -40.4%, worst -58.0%.
**Deflated Sharpe:** 0.22 probability the edge is real after 22 trials.
**2020:** return -18.3%, max DD -30.3%, 180 trades (in-sample).
**2022:** return -32.8%, max DD -33.8%, 168 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -18.3%, max drawdown -30.3%.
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
| Total return | -27.9% | -12.4% | -46.0% |
| Sharpe | -0.55 | -0.35 | -1.66 |
| Max drawdown | -29.4% | -26.1% | -46.5% |
| Trades | 919 | 727 | 760 |
| Win rate | 59% | 58% | 53% |
| Avg R (after costs) | -0.03 | -0.02 | -0.08 |
| Profit factor | 0.82 | 0.90 | 0.64 |

**Walk-forward:** 11 windows, Sharpe -0.43, return -25.0%, 27% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -20.5%, 95th-percentile -34.1%, worst -44.3%.
**Deflated Sharpe:** 0.11 probability the edge is real after 22 trials.
**2020:** return -6.7%, max DD -19.3%, 172 trades (in-sample).
**2022:** return -10.9%, max DD -12.1%, 50 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 81% of out-of-sample days.
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -6.7%, max drawdown -19.3%.
- 2022: return -10.9%, max drawdown -12.1%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.11 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.20).

## pullback_reversion — FAIL (9/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -27.3% | -16.3% | -55.0% |
| Sharpe | -0.38 | -0.43 | -1.95 |
| Max drawdown | -32.7% | -33.3% | -56.3% |
| Trades | 1412 | 849 | 887 |
| Win rate | 60% | 57% | 52% |
| Avg R (after costs) | -0.02 | -0.02 | -0.10 |
| Profit factor | 0.88 | 0.88 | 0.59 |

**Walk-forward:** 11 windows, Sharpe -0.43, return -30.8%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -22.6%, 95th-percentile -37.2%, worst -49.5%.
**Deflated Sharpe:** 0.09 probability the edge is real after 22 trials.
**2020:** return -8.2%, max DD -27.5%, 248 trades (in-sample).
**2022:** return -16.2%, max DD -19.9%, 230 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -8.2%, max drawdown -27.5%.
- 2022: return -16.2%, max drawdown -19.9%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.09 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.10).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -18.0% | -30.2% | -25.9% |
| Sharpe | -0.27 | -1.04 | -0.80 |
| Max drawdown | -30.4% | -36.1% | -34.8% |
| Trades | 424 | 284 | 251 |
| Win rate | 47% | 41% | 42% |
| Avg R (after costs) | -0.05 | -0.13 | -0.11 |
| Profit factor | 0.87 | 0.73 | 0.73 |

**Walk-forward:** 11 windows, Sharpe -0.32, return -19.1%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -33.4%, 95th-percentile -46.1%, worst -54.1%.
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
