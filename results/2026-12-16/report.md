# Strategist report — 2026-12-16

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-14, 989 tickers with usable history, earnings dates for 989
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 827, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-05 · Out-of-sample: 2024-04-08 → 2026-12-14
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 14/25 | 0.36 | 0.49 | 135 | +0.05 | FAIL |
| 2 | pullback_regime | 10/25 | -0.33 | 0.13 | 753 | -0.01 | FAIL |
| 3 | pullback_reversion | 9/25 | -0.38 | 0.11 | 865 | -0.02 | FAIL |
| 4 | volume_breakout | 9/25 | -0.64 | 0.05 | 516 | -0.07 | FAIL |
| 5 | earnings_drift | 9/25 | -0.94 | 0.02 | 286 | -0.12 | FAIL |

## insider_cluster — FAIL (14/25)

**Thesis:** Several officers/directors buying their own stock on the open market within days signals undervaluation; thinly covered small caps price it in slowly.
**Who's on the other side:** Sellers without the insiders' information; analysts slow to notice.

**Rules:** ENTRY: on a Form 4 filing date, >= 2 distinct Directors/Officers have filed open-market buys in the last 10 days totalling >= $100,000 (first crossing) -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"min_insiders": 2, "window_days": 10, "min_value": 100000, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -6.5% | +6.0% | +0.4% |
| Sharpe | -0.11 | 0.36 | 0.05 |
| Max drawdown | -16.4% | -7.1% | -13.2% |
| Trades | 260 | 135 | 136 |
| Win rate | 42% | 45% | 35% |
| Avg R (after costs) | -0.02 | +0.05 | +0.02 |
| Profit factor | 0.90 | 1.19 | 1.05 |

**Walk-forward:** 11 windows, Sharpe 0.06, return +1.1%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -5.9%, 95th-percentile -11.3%, worst -16.3%.
**Deflated Sharpe:** 0.49 probability the edge is real after 22 trials.
**2020:** return -8.0%, max DD -15.6%, 68 trades (in-sample).
**2022:** return -1.2%, max DD -5.5%, 49 trades (in-sample).
**Market condition that breaks it:** downtrend/low-vol

Score: OOS Sharpe 2 · Deflated Sharpe 1 · Max DD 5 · Trade count 4 · Edge after costs 2 = **14/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge more than halves with worse fills/timing.
- 2020: return -8.0%, max drawdown -15.6%.
- 2022: return -1.2%, max drawdown -5.5%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.49 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/low-vol (avg R -0.53).

## pullback_regime — FAIL (10/25)

**Thesis:** Same 2-day selloff reversion in uptrending stocks, but only while the small-cap market (IJR) is above its 200-day SMA; dips in a falling market keep falling.
**Who's on the other side:** Panic sellers and stop-loss cascades in an otherwise healthy market.

**Rules:** ENTRY: IJR close > IJR 200SMA and close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -20.2% | -11.8% | -48.5% |
| Sharpe | -0.38 | -0.33 | -1.73 |
| Max drawdown | -27.8% | -23.4% | -48.5% |
| Trades | 903 | 753 | 777 |
| Win rate | 59% | 59% | 53% |
| Avg R (after costs) | -0.02 | -0.01 | -0.09 |
| Profit factor | 0.86 | 0.92 | 0.62 |

**Walk-forward:** 11 windows, Sharpe -0.27, return -17.6%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -18.7%, 95th-percentile -32.6%, worst -42.4%.
**Deflated Sharpe:** 0.13 probability the edge is real after 22 trials.
**2020:** return -8.0%, max DD -20.1%, 168 trades (in-sample).
**2022:** return -9.6%, max DD -10.2%, 49 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 83% of out-of-sample days.
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -8.0%, max drawdown -20.1%.
- 2022: return -9.6%, max drawdown -10.2%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.13 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.20).

## pullback_reversion — FAIL (9/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -25.6% | -14.8% | -57.5% |
| Sharpe | -0.35 | -0.38 | -2.10 |
| Max drawdown | -34.4% | -30.0% | -57.5% |
| Trades | 1399 | 865 | 893 |
| Win rate | 60% | 58% | 52% |
| Avg R (after costs) | -0.02 | -0.02 | -0.10 |
| Profit factor | 0.88 | 0.91 | 0.57 |

**Walk-forward:** 11 windows, Sharpe -0.44, return -31.8%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -21.1%, 95th-percentile -36.5%, worst -52.9%.
**Deflated Sharpe:** 0.11 probability the edge is real after 22 trials.
**2020:** return -10.1%, max DD -28.4%, 245 trades (in-sample).
**2022:** return -17.8%, max DD -21.8%, 233 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -10.1%, max drawdown -28.4%.
- 2022: return -17.8%, max drawdown -21.8%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.11 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.10).

## volume_breakout — FAIL (9/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 20-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 20, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -13.0% | -31.0% | -35.9% |
| Sharpe | 0.01 | -0.64 | -0.80 |
| Max drawdown | -51.9% | -33.3% | -43.0% |
| Trades | 957 | 516 | 522 |
| Win rate | 45% | 42% | 38% |
| Avg R (after costs) | -0.00 | -0.07 | -0.09 |
| Profit factor | 0.96 | 0.83 | 0.81 |

**Walk-forward:** 11 windows, Sharpe -0.48, return -55.1%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -35.0%, 95th-percentile -51.8%, worst -62.1%.
**Deflated Sharpe:** 0.05 probability the edge is real after 22 trials.
**2020:** return -20.3%, max DD -31.3%, 186 trades (in-sample).
**2022:** return -29.6%, max DD -31.8%, 178 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -20.3%, max drawdown -31.3%.
- 2022: return -29.6%, max drawdown -31.8%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.05 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.27).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -19.0% | -27.8% | -25.5% |
| Sharpe | -0.29 | -0.94 | -0.79 |
| Max drawdown | -29.3% | -34.3% | -34.7% |
| Trades | 425 | 286 | 253 |
| Win rate | 46% | 42% | 42% |
| Avg R (after costs) | -0.05 | -0.12 | -0.11 |
| Profit factor | 0.86 | 0.75 | 0.73 |

**Walk-forward:** 11 windows, Sharpe -0.48, return -26.2%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -31.3%, 95th-percentile -45.1%, worst -54.2%.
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
- Weakest regime: downtrend/high-vol (avg R -0.15).
