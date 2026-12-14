# Strategist report — 2026-12-14

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-14, 989 tickers with usable history, earnings dates for 989
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 827, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-05 · Out-of-sample: 2024-04-08 → 2026-12-14
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 14/25 | 0.36 | 0.47 | 135 | +0.05 | FAIL |
| 2 | pullback_regime | 10/25 | -0.35 | 0.11 | 750 | -0.02 | FAIL |
| 3 | volume_breakout | 9/25 | -0.65 | 0.04 | 517 | -0.07 | FAIL |
| 4 | pullback_reversion | 9/25 | -0.91 | 0.01 | 945 | -0.03 | FAIL |
| 5 | earnings_drift | 9/25 | -0.92 | 0.02 | 286 | -0.12 | FAIL |

## insider_cluster — FAIL (14/25)

**Thesis:** Several officers/directors buying their own stock on the open market within days signals undervaluation; thinly covered small caps price it in slowly.
**Who's on the other side:** Sellers without the insiders' information; analysts slow to notice.

**Rules:** ENTRY: on a Form 4 filing date, >= 2 distinct Directors/Officers have filed open-market buys in the last 10 days totalling >= $100,000 (first crossing) -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"min_insiders": 2, "window_days": 10, "min_value": 100000, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -6.5% | +6.1% | +0.4% |
| Sharpe | -0.11 | 0.36 | 0.05 |
| Max drawdown | -16.4% | -7.1% | -13.2% |
| Trades | 260 | 135 | 136 |
| Win rate | 42% | 45% | 35% |
| Avg R (after costs) | -0.02 | +0.05 | +0.02 |
| Profit factor | 0.90 | 1.19 | 1.05 |

**Walk-forward:** 11 windows, Sharpe 0.06, return +1.1%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -5.8%, 95th-percentile -11.3%, worst -16.3%.
**Deflated Sharpe:** 0.47 probability the edge is real after 22 trials.
**2020:** return -8.1%, max DD -15.6%, 68 trades (in-sample).
**2022:** return -1.2%, max DD -5.5%, 49 trades (in-sample).
**Market condition that breaks it:** downtrend/low-vol

Score: OOS Sharpe 2 · Deflated Sharpe 1 · Max DD 5 · Trade count 4 · Edge after costs 2 = **14/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge more than halves with worse fills/timing.
- 2020: return -8.1%, max drawdown -15.6%.
- 2022: return -1.2%, max drawdown -5.5%.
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
| Total return | -24.4% | -12.7% | -49.5% |
| Sharpe | -0.47 | -0.35 | -1.79 |
| Max drawdown | -30.9% | -23.1% | -49.5% |
| Trades | 911 | 750 | 775 |
| Win rate | 59% | 59% | 53% |
| Avg R (after costs) | -0.03 | -0.02 | -0.09 |
| Profit factor | 0.83 | 0.91 | 0.61 |

**Walk-forward:** 11 windows, Sharpe -0.29, return -18.7%, 27% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -19.2%, 95th-percentile -32.6%, worst -44.4%.
**Deflated Sharpe:** 0.11 probability the edge is real after 22 trials.
**2020:** return -9.2%, max DD -21.4%, 172 trades (in-sample).
**2022:** return -11.3%, max DD -11.9%, 49 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 83% of out-of-sample days.
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -9.2%, max drawdown -21.4%.
- 2022: return -11.3%, max drawdown -11.9%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.11 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.20).

## volume_breakout — FAIL (9/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 20-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 20, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -13.1% | -31.0% | -36.0% |
| Sharpe | 0.01 | -0.65 | -0.80 |
| Max drawdown | -51.9% | -34.5% | -43.0% |
| Trades | 957 | 517 | 522 |
| Win rate | 45% | 42% | 38% |
| Avg R (after costs) | -0.00 | -0.07 | -0.09 |
| Profit factor | 0.96 | 0.83 | 0.82 |

**Walk-forward:** 11 windows, Sharpe -0.49, return -55.8%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -35.3%, 95th-percentile -51.4%, worst -67.6%.
**Deflated Sharpe:** 0.04 probability the edge is real after 22 trials.
**2020:** return -20.3%, max DD -31.3%, 186 trades (in-sample).
**2022:** return -29.5%, max DD -31.8%, 178 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -20.3%, max drawdown -31.3%.
- 2022: return -29.5%, max drawdown -31.8%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.04 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.29).

## pullback_reversion — FAIL (9/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 5 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 5, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -29.0% | -29.8% | -57.2% |
| Sharpe | -0.43 | -0.91 | -2.11 |
| Max drawdown | -36.8% | -36.6% | -57.2% |
| Trades | 1517 | 945 | 989 |
| Win rate | 58% | 55% | 51% |
| Avg R (after costs) | -0.02 | -0.03 | -0.09 |
| Profit factor | 0.88 | 0.82 | 0.59 |

**Walk-forward:** 11 windows, Sharpe -0.52, return -35.8%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -32.3%, 95th-percentile -45.4%, worst -55.0%.
**Deflated Sharpe:** 0.01 probability the edge is real after 22 trials.
**2020:** return -8.0%, max DD -28.5%, 266 trades (in-sample).
**2022:** return -19.4%, max DD -22.7%, 245 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -8.0%, max drawdown -28.5%.
- 2022: return -19.4%, max drawdown -22.7%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.01 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.10).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -19.0% | -27.3% | -25.4% |
| Sharpe | -0.29 | -0.92 | -0.79 |
| Max drawdown | -29.3% | -34.0% | -34.7% |
| Trades | 425 | 286 | 253 |
| Win rate | 46% | 42% | 42% |
| Avg R (after costs) | -0.05 | -0.12 | -0.11 |
| Profit factor | 0.86 | 0.75 | 0.73 |

**Walk-forward:** 11 windows, Sharpe -0.48, return -26.2%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -31.0%, 95th-percentile -44.8%, worst -53.9%.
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
