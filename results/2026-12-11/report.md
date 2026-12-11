# Strategist report — 2026-12-11

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-11, 986 tickers with usable history, earnings dates for 986
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 824, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-04 · Out-of-sample: 2024-04-05 → 2026-12-11
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 15/25 | 0.38 | 0.52 | 135 | +0.05 | FAIL |
| 2 | pullback_regime | 10/25 | -0.40 | 0.11 | 757 | -0.02 | FAIL |
| 3 | pullback_reversion | 10/25 | -0.43 | 0.11 | 866 | -0.02 | FAIL |
| 4 | volume_breakout | 9/25 | -0.23 | 0.18 | 507 | -0.01 | FAIL |
| 5 | earnings_drift | 9/25 | -0.92 | 0.02 | 286 | -0.11 | FAIL |

## insider_cluster — FAIL (15/25)

**Thesis:** Several officers/directors buying their own stock on the open market within days signals undervaluation; thinly covered small caps price it in slowly.
**Who's on the other side:** Sellers without the insiders' information; analysts slow to notice.

**Rules:** ENTRY: on a Form 4 filing date, >= 2 distinct Directors/Officers have filed open-market buys in the last 10 days totalling >= $100,000 (first crossing) -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"min_insiders": 2, "window_days": 10, "min_value": 100000, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -8.1% | +6.3% | +0.8% |
| Sharpe | -0.15 | 0.38 | 0.08 |
| Max drawdown | -16.3% | -7.1% | -13.1% |
| Trades | 257 | 135 | 136 |
| Win rate | 42% | 45% | 35% |
| Avg R (after costs) | -0.03 | +0.05 | +0.02 |
| Profit factor | 0.87 | 1.20 | 1.05 |

**Walk-forward:** 11 windows, Sharpe -0.03, return -1.6%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -5.8%, 95th-percentile -11.2%, worst -16.1%.
**Deflated Sharpe:** 0.52 probability the edge is real after 22 trials.
**2020:** return -7.5%, max DD -15.5%, 67 trades (in-sample).
**2022:** return -1.1%, max DD -5.6%, 49 trades (in-sample).
**Market condition that breaks it:** downtrend/low-vol

Score: OOS Sharpe 2 · Deflated Sharpe 2 · Max DD 5 · Trade count 4 · Edge after costs 2 = **15/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge more than halves with worse fills/timing.
- 2020: return -7.5%, max drawdown -15.5%.
- 2022: return -1.1%, max drawdown -5.6%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.52 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/low-vol (avg R -0.53).

## pullback_regime — FAIL (10/25)

**Thesis:** Same 2-day selloff reversion in uptrending stocks, but only while the small-cap market (IJR) is above its 200-day SMA; dips in a falling market keep falling.
**Who's on the other side:** Panic sellers and stop-loss cascades in an otherwise healthy market.

**Rules:** ENTRY: IJR close > IJR 200SMA and close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -25.9% | -14.1% | -49.7% |
| Sharpe | -0.51 | -0.40 | -1.85 |
| Max drawdown | -31.4% | -24.7% | -49.8% |
| Trades | 901 | 757 | 777 |
| Win rate | 59% | 59% | 53% |
| Avg R (after costs) | -0.03 | -0.02 | -0.09 |
| Profit factor | 0.82 | 0.90 | 0.60 |

**Walk-forward:** 11 windows, Sharpe -0.39, return -23.5%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -20.1%, 95th-percentile -34.1%, worst -47.3%.
**Deflated Sharpe:** 0.11 probability the edge is real after 22 trials.
**2020:** return -8.6%, max DD -20.6%, 171 trades (in-sample).
**2022:** return -11.2%, max DD -11.8%, 49 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 83% of out-of-sample days.
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -8.6%, max drawdown -20.6%.
- 2022: return -11.2%, max drawdown -11.8%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.11 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.19).

## pullback_reversion — FAIL (10/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -29.0% | -16.2% | -56.8% |
| Sharpe | -0.42 | -0.43 | -2.06 |
| Max drawdown | -37.0% | -29.3% | -56.8% |
| Trades | 1392 | 866 | 892 |
| Win rate | 59% | 58% | 52% |
| Avg R (after costs) | -0.02 | -0.02 | -0.10 |
| Profit factor | 0.87 | 0.90 | 0.57 |

**Walk-forward:** 11 windows, Sharpe -0.43, return -31.6%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -22.3%, 95th-percentile -36.0%, worst -48.7%.
**Deflated Sharpe:** 0.11 probability the edge is real after 22 trials.
**2020:** return -10.9%, max DD -29.5%, 246 trades (in-sample).
**2022:** return -18.6%, max DD -22.1%, 233 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -10.9%, max drawdown -29.5%.
- 2022: return -18.6%, max drawdown -22.1%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.11 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.09).

## volume_breakout — FAIL (9/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 50-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 50, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -19.9% | -14.5% | -26.5% |
| Sharpe | -0.06 | -0.23 | -0.52 |
| Max drawdown | -52.7% | -34.3% | -33.5% |
| Trades | 940 | 507 | 510 |
| Win rate | 45% | 45% | 39% |
| Avg R (after costs) | -0.01 | -0.01 | -0.06 |
| Profit factor | 0.94 | 0.92 | 0.86 |

**Walk-forward:** 11 windows, Sharpe -0.43, return -50.3%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -25.6%, 95th-percentile -42.5%, worst -52.6%.
**Deflated Sharpe:** 0.18 probability the edge is real after 22 trials.
**2020:** return -18.1%, max DD -29.7%, 179 trades (in-sample).
**2022:** return -33.0%, max DD -33.3%, 168 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -18.1%, max drawdown -29.7%.
- 2022: return -33.0%, max drawdown -33.3%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.18 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.22).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -18.3% | -27.4% | -25.4% |
| Sharpe | -0.28 | -0.92 | -0.78 |
| Max drawdown | -29.3% | -34.2% | -34.7% |
| Trades | 424 | 286 | 253 |
| Win rate | 46% | 42% | 42% |
| Avg R (after costs) | -0.04 | -0.11 | -0.11 |
| Profit factor | 0.87 | 0.75 | 0.73 |

**Walk-forward:** 11 windows, Sharpe -0.47, return -25.9%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -31.1%, 95th-percentile -45.0%, worst -54.0%.
**Deflated Sharpe:** 0.02 probability the edge is real after 22 trials.
**2020:** return -19.1%, max DD -20.7%, 76 trades (in-sample).
**2022:** return +5.3%, max DD -9.6%, 80 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -19.1%, max drawdown -20.7%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.02 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.14).
