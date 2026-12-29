# Strategist report — 2026-12-29

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-28, 992 tickers with usable history, earnings dates for 992
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 831, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-15 · Out-of-sample: 2024-04-16 → 2026-12-28
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 14/25 | 0.34 | 0.46 | 136 | +0.05 | FAIL |
| 2 | volume_breakout | 10/25 | -0.15 | 0.19 | 514 | -0.01 | FAIL |
| 3 | pullback_regime | 10/25 | -0.23 | 0.14 | 741 | -0.01 | FAIL |
| 4 | pullback_reversion | 9/25 | -0.28 | 0.12 | 858 | -0.02 | FAIL |
| 5 | earnings_drift | 9/25 | -1.01 | 0.01 | 284 | -0.12 | FAIL |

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
**Deflated Sharpe:** 0.46 probability the edge is real after 22 trials.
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
- Deflated Sharpe 0.46 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/low-vol (avg R -0.53).

## volume_breakout — FAIL (10/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 50-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 50, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -19.3% | -11.2% | -19.8% |
| Sharpe | -0.05 | -0.15 | -0.34 |
| Max drawdown | -52.0% | -29.6% | -31.4% |
| Trades | 940 | 514 | 513 |
| Win rate | 45% | 44% | 41% |
| Avg R (after costs) | -0.01 | -0.01 | -0.04 |
| Profit factor | 0.94 | 0.95 | 0.90 |

**Walk-forward:** 11 windows, Sharpe -0.46, return -54.0%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -24.4%, 95th-percentile -42.1%, worst -55.3%.
**Deflated Sharpe:** 0.19 probability the edge is real after 22 trials.
**2020:** return -16.8%, max DD -29.0%, 179 trades (in-sample).
**2022:** return -32.9%, max DD -33.9%, 168 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -16.8%, max drawdown -29.0%.
- 2022: return -32.9%, max drawdown -33.9%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.19 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.24).

## pullback_regime — FAIL (10/25)

**Thesis:** Same 2-day selloff reversion in uptrending stocks, but only while the small-cap market (IJR) is above its 200-day SMA; dips in a falling market keep falling.
**Who's on the other side:** Panic sellers and stop-loss cascades in an otherwise healthy market.

**Rules:** ENTRY: IJR close > IJR 200SMA and close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -27.4% | -9.0% | -47.0% |
| Sharpe | -0.54 | -0.23 | -1.70 |
| Max drawdown | -31.1% | -23.6% | -47.0% |
| Trades | 922 | 741 | 765 |
| Win rate | 59% | 59% | 53% |
| Avg R (after costs) | -0.03 | -0.01 | -0.09 |
| Profit factor | 0.81 | 0.93 | 0.63 |

**Walk-forward:** 11 windows, Sharpe -0.19, return -14.0%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -17.9%, 95th-percentile -31.0%, worst -43.8%.
**Deflated Sharpe:** 0.14 probability the edge is real after 22 trials.
**2020:** return -6.7%, max DD -19.2%, 172 trades (in-sample).
**2022:** return -11.3%, max DD -11.9%, 49 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 82% of out-of-sample days.
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -6.7%, max drawdown -19.2%.
- 2022: return -11.3%, max drawdown -11.9%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.14 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.20).

## pullback_reversion — FAIL (9/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -28.2% | -11.7% | -54.8% |
| Sharpe | -0.40 | -0.28 | -1.94 |
| Max drawdown | -34.5% | -31.1% | -55.9% |
| Trades | 1415 | 858 | 890 |
| Win rate | 60% | 59% | 52% |
| Avg R (after costs) | -0.02 | -0.02 | -0.10 |
| Profit factor | 0.88 | 0.92 | 0.60 |

**Walk-forward:** 11 windows, Sharpe -0.38, return -27.9%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -20.5%, 95th-percentile -34.0%, worst -47.0%.
**Deflated Sharpe:** 0.12 probability the edge is real after 22 trials.
**2020:** return -8.8%, max DD -28.0%, 248 trades (in-sample).
**2022:** return -15.2%, max DD -19.0%, 232 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -8.8%, max drawdown -28.0%.
- 2022: return -15.2%, max drawdown -19.0%.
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
| Total return | -18.6% | -29.4% | -25.8% |
| Sharpe | -0.29 | -1.01 | -0.80 |
| Max drawdown | -31.2% | -35.8% | -34.7% |
| Trades | 424 | 284 | 251 |
| Win rate | 46% | 41% | 42% |
| Avg R (after costs) | -0.05 | -0.12 | -0.11 |
| Profit factor | 0.86 | 0.73 | 0.73 |

**Walk-forward:** 11 windows, Sharpe -0.41, return -22.5%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -32.7%, 95th-percentile -45.4%, worst -53.2%.
**Deflated Sharpe:** 0.01 probability the edge is real after 22 trials.
**2020:** return -20.0%, max DD -21.6%, 77 trades (in-sample).
**2022:** return +5.6%, max DD -10.8%, 79 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -20.0%, max drawdown -21.6%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.01 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.20).
