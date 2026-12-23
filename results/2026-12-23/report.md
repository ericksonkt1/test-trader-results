# Strategist report — 2026-12-23

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-21, 993 tickers with usable history, earnings dates for 993
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 832, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-10 · Out-of-sample: 2024-04-11 → 2026-12-21
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 14/25 | 0.36 | 0.47 | 135 | +0.05 | FAIL |
| 2 | pullback_regime | 10/25 | -0.42 | 0.09 | 742 | -0.02 | FAIL |
| 3 | pullback_reversion | 9/25 | -0.47 | 0.08 | 857 | -0.02 | FAIL |
| 4 | volume_breakout | 9/25 | -0.60 | 0.05 | 517 | -0.06 | FAIL |
| 5 | earnings_drift | 9/25 | -1.03 | 0.01 | 285 | -0.13 | FAIL |

## insider_cluster — FAIL (14/25)

**Thesis:** Several officers/directors buying their own stock on the open market within days signals undervaluation; thinly covered small caps price it in slowly.
**Who's on the other side:** Sellers without the insiders' information; analysts slow to notice.

**Rules:** ENTRY: on a Form 4 filing date, >= 2 distinct Directors/Officers have filed open-market buys in the last 10 days totalling >= $100,000 (first crossing) -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"min_insiders": 2, "window_days": 10, "min_value": 100000, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -4.0% | +6.1% | +0.6% |
| Sharpe | -0.05 | 0.36 | 0.07 |
| Max drawdown | -16.4% | -7.1% | -13.3% |
| Trades | 265 | 135 | 136 |
| Win rate | 42% | 45% | 35% |
| Avg R (after costs) | -0.01 | +0.05 | +0.02 |
| Profit factor | 0.94 | 1.19 | 1.04 |

**Walk-forward:** 11 windows, Sharpe 0.07, return +1.2%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -5.8%, 95th-percentile -11.3%, worst -16.2%.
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
| Total return | -24.6% | -14.4% | -49.5% |
| Sharpe | -0.48 | -0.42 | -1.83 |
| Max drawdown | -30.7% | -23.2% | -49.5% |
| Trades | 917 | 742 | 771 |
| Win rate | 59% | 58% | 53% |
| Avg R (after costs) | -0.03 | -0.02 | -0.09 |
| Profit factor | 0.82 | 0.91 | 0.61 |

**Walk-forward:** 11 windows, Sharpe -0.22, return -15.0%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -19.0%, 95th-percentile -34.6%, worst -43.3%.
**Deflated Sharpe:** 0.09 probability the edge is real after 22 trials.
**2020:** return -7.9%, max DD -20.4%, 173 trades (in-sample).
**2022:** return -10.1%, max DD -10.7%, 48 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 82% of out-of-sample days.
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -7.9%, max drawdown -20.4%.
- 2022: return -10.1%, max drawdown -10.7%.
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
| Total return | -28.5% | -17.5% | -56.9% |
| Sharpe | -0.41 | -0.47 | -2.06 |
| Max drawdown | -36.3% | -31.2% | -57.8% |
| Trades | 1410 | 857 | 894 |
| Win rate | 60% | 58% | 52% |
| Avg R (after costs) | -0.02 | -0.02 | -0.10 |
| Profit factor | 0.87 | 0.90 | 0.58 |

**Walk-forward:** 11 windows, Sharpe -0.45, return -31.1%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -21.9%, 95th-percentile -37.9%, worst -45.5%.
**Deflated Sharpe:** 0.08 probability the edge is real after 22 trials.
**2020:** return -9.6%, max DD -29.2%, 250 trades (in-sample).
**2022:** return -15.7%, max DD -19.6%, 228 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -9.6%, max drawdown -29.2%.
- 2022: return -15.7%, max drawdown -19.6%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.08 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.09).

## volume_breakout — FAIL (9/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 20-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 20, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -16.3% | -29.5% | -34.8% |
| Sharpe | -0.02 | -0.60 | -0.76 |
| Max drawdown | -50.3% | -33.9% | -43.0% |
| Trades | 962 | 517 | 529 |
| Win rate | 45% | 42% | 38% |
| Avg R (after costs) | -0.01 | -0.06 | -0.09 |
| Profit factor | 0.94 | 0.86 | 0.82 |

**Walk-forward:** 11 windows, Sharpe -0.43, return -52.3%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -32.2%, 95th-percentile -50.3%, worst -65.2%.
**Deflated Sharpe:** 0.05 probability the edge is real after 22 trials.
**2020:** return -21.1%, max DD -31.2%, 186 trades (in-sample).
**2022:** return -30.8%, max DD -32.9%, 178 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -21.1%, max drawdown -31.2%.
- 2022: return -30.8%, max drawdown -32.9%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.05 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.25).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -17.1% | -30.0% | -24.2% |
| Sharpe | -0.25 | -1.03 | -0.73 |
| Max drawdown | -28.5% | -36.7% | -33.6% |
| Trades | 426 | 285 | 251 |
| Win rate | 47% | 41% | 42% |
| Avg R (after costs) | -0.04 | -0.13 | -0.10 |
| Profit factor | 0.87 | 0.73 | 0.75 |

**Walk-forward:** 11 windows, Sharpe -0.40, return -23.5%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -33.5%, 95th-percentile -46.9%, worst -54.8%.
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
- Weakest regime: downtrend/high-vol (avg R -0.19).
