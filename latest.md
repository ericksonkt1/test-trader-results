# Strategist report — 2026-12-25

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-24, 991 tickers with usable history, earnings dates for 991
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 831, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-12 · Out-of-sample: 2024-04-15 → 2026-12-24
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 14/25 | 0.36 | 0.48 | 135 | +0.05 | FAIL |
| 2 | volume_breakout | 10/25 | -0.05 | 0.22 | 514 | -0.01 | FAIL |
| 3 | pullback_regime | 10/25 | -0.40 | 0.09 | 738 | -0.02 | FAIL |
| 4 | pullback_reversion | 9/25 | -0.42 | 0.08 | 854 | -0.02 | FAIL |
| 5 | earnings_drift | 9/25 | -1.00 | 0.01 | 284 | -0.13 | FAIL |

## insider_cluster — FAIL (14/25)

**Thesis:** Several officers/directors buying their own stock on the open market within days signals undervaluation; thinly covered small caps price it in slowly.
**Who's on the other side:** Sellers without the insiders' information; analysts slow to notice.

**Rules:** ENTRY: on a Form 4 filing date, >= 2 distinct Directors/Officers have filed open-market buys in the last 10 days totalling >= $100,000 (first crossing) -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"min_insiders": 2, "window_days": 10, "min_value": 100000, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -4.0% | +6.1% | +1.4% |
| Sharpe | -0.05 | 0.36 | 0.11 |
| Max drawdown | -16.4% | -7.1% | -13.3% |
| Trades | 265 | 135 | 136 |
| Win rate | 42% | 45% | 35% |
| Avg R (after costs) | -0.01 | +0.05 | +0.02 |
| Profit factor | 0.94 | 1.19 | 1.04 |

**Walk-forward:** 11 windows, Sharpe 0.07, return +1.2%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -5.8%, 95th-percentile -11.3%, worst -16.2%.
**Deflated Sharpe:** 0.48 probability the edge is real after 22 trials.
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
- Deflated Sharpe 0.48 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/low-vol (avg R -0.53).

## volume_breakout — FAIL (10/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 50-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 50, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -18.8% | -7.0% | -19.7% |
| Sharpe | -0.05 | -0.05 | -0.35 |
| Max drawdown | -51.9% | -27.2% | -31.4% |
| Trades | 943 | 514 | 512 |
| Win rate | 45% | 44% | 40% |
| Avg R (after costs) | -0.01 | -0.01 | -0.05 |
| Profit factor | 0.94 | 0.97 | 0.90 |

**Walk-forward:** 11 windows, Sharpe -0.36, return -47.7%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -22.9%, 95th-percentile -39.2%, worst -50.4%.
**Deflated Sharpe:** 0.22 probability the edge is real after 22 trials.
**2020:** return -16.8%, max DD -29.0%, 179 trades (in-sample).
**2022:** return -32.8%, max DD -33.8%, 168 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -16.8%, max drawdown -29.0%.
- 2022: return -32.8%, max drawdown -33.8%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.22 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.25).

## pullback_regime — FAIL (10/25)

**Thesis:** Same 2-day selloff reversion in uptrending stocks, but only while the small-cap market (IJR) is above its 200-day SMA; dips in a falling market keep falling.
**Who's on the other side:** Panic sellers and stop-loss cascades in an otherwise healthy market.

**Rules:** ENTRY: IJR close > IJR 200SMA and close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -24.2% | -13.8% | -47.9% |
| Sharpe | -0.46 | -0.40 | -1.75 |
| Max drawdown | -29.2% | -24.8% | -47.9% |
| Trades | 917 | 738 | 768 |
| Win rate | 59% | 58% | 53% |
| Avg R (after costs) | -0.03 | -0.02 | -0.09 |
| Profit factor | 0.83 | 0.90 | 0.62 |

**Walk-forward:** 11 windows, Sharpe -0.27, return -17.7%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -20.1%, 95th-percentile -33.3%, worst -52.0%.
**Deflated Sharpe:** 0.09 probability the edge is real after 22 trials.
**2020:** return -5.9%, max DD -19.1%, 172 trades (in-sample).
**2022:** return -10.3%, max DD -10.9%, 48 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 82% of out-of-sample days.
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -5.9%, max drawdown -19.1%.
- 2022: return -10.3%, max drawdown -10.9%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.09 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.20).

## pullback_reversion — FAIL (9/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -24.5% | -15.9% | -55.0% |
| Sharpe | -0.33 | -0.42 | -1.93 |
| Max drawdown | -33.3% | -31.6% | -56.1% |
| Trades | 1407 | 854 | 894 |
| Win rate | 60% | 58% | 52% |
| Avg R (after costs) | -0.02 | -0.02 | -0.10 |
| Profit factor | 0.89 | 0.90 | 0.59 |

**Walk-forward:** 11 windows, Sharpe -0.38, return -27.6%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -21.9%, 95th-percentile -36.5%, worst -49.5%.
**Deflated Sharpe:** 0.08 probability the edge is real after 22 trials.
**2020:** return -8.7%, max DD -28.1%, 247 trades (in-sample).
**2022:** return -14.6%, max DD -18.7%, 229 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -8.7%, max drawdown -28.1%.
- 2022: return -14.6%, max drawdown -18.7%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.08 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.09).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -19.0% | -29.2% | -24.5% |
| Sharpe | -0.29 | -1.00 | -0.74 |
| Max drawdown | -31.2% | -35.5% | -33.8% |
| Trades | 424 | 284 | 251 |
| Win rate | 46% | 41% | 42% |
| Avg R (after costs) | -0.05 | -0.13 | -0.10 |
| Profit factor | 0.86 | 0.73 | 0.74 |

**Walk-forward:** 11 windows, Sharpe -0.42, return -23.2%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -32.5%, 95th-percentile -45.3%, worst -52.7%.
**Deflated Sharpe:** 0.01 probability the edge is real after 22 trials.
**2020:** return -20.0%, max DD -21.6%, 77 trades (in-sample).
**2022:** return +5.2%, max DD -10.8%, 79 trades (in-sample).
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
