# Strategist report — 2026-12-10

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-10, 986 tickers with usable history, earnings dates for 986
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 824, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-03 · Out-of-sample: 2024-04-04 → 2026-12-10
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 15/25 | 0.38 | 0.51 | 135 | +0.05 | FAIL |
| 2 | pullback_regime | 10/25 | -0.34 | 0.13 | 753 | -0.01 | FAIL |
| 3 | volume_breakout | 9/25 | -0.12 | 0.21 | 510 | -0.02 | FAIL |
| 4 | pullback_reversion | 9/25 | -0.85 | 0.02 | 945 | -0.03 | FAIL |
| 5 | earnings_drift | 9/25 | -0.88 | 0.02 | 286 | -0.11 | FAIL |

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
**Deflated Sharpe:** 0.51 probability the edge is real after 22 trials.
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
- Deflated Sharpe 0.51 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/low-vol (avg R -0.53).

## pullback_regime — FAIL (10/25)

**Thesis:** Same 2-day selloff reversion in uptrending stocks, but only while the small-cap market (IJR) is above its 200-day SMA; dips in a falling market keep falling.
**Who's on the other side:** Panic sellers and stop-loss cascades in an otherwise healthy market.

**Rules:** ENTRY: IJR close > IJR 200SMA and close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -23.6% | -12.4% | -49.2% |
| Sharpe | -0.45 | -0.34 | -1.82 |
| Max drawdown | -30.1% | -25.0% | -49.5% |
| Trades | 909 | 753 | 775 |
| Win rate | 60% | 59% | 52% |
| Avg R (after costs) | -0.03 | -0.01 | -0.09 |
| Profit factor | 0.84 | 0.91 | 0.60 |

**Walk-forward:** 11 windows, Sharpe -0.29, return -19.0%, 27% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -19.7%, 95th-percentile -33.1%, worst -42.2%.
**Deflated Sharpe:** 0.13 probability the edge is real after 22 trials.
**2020:** return -7.7%, max DD -20.8%, 173 trades (in-sample).
**2022:** return -11.0%, max DD -12.2%, 50 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 83% of out-of-sample days.
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -7.7%, max drawdown -20.8%.
- 2022: return -11.0%, max drawdown -12.2%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.13 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.15).

## volume_breakout — FAIL (9/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 50-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 50, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -19.1% | -9.9% | -25.4% |
| Sharpe | -0.05 | -0.12 | -0.49 |
| Max drawdown | -52.7% | -30.5% | -33.6% |
| Trades | 939 | 510 | 509 |
| Win rate | 45% | 45% | 39% |
| Avg R (after costs) | -0.01 | -0.02 | -0.06 |
| Profit factor | 0.95 | 0.94 | 0.86 |

**Walk-forward:** 11 windows, Sharpe -0.43, return -50.2%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -25.2%, 95th-percentile -42.6%, worst -53.4%.
**Deflated Sharpe:** 0.21 probability the edge is real after 22 trials.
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
- Deflated Sharpe 0.21 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.22).

## pullback_reversion — FAIL (9/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 5 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 5, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -28.1% | -28.1% | -56.7% |
| Sharpe | -0.41 | -0.85 | -2.07 |
| Max drawdown | -36.3% | -35.7% | -56.9% |
| Trades | 1517 | 945 | 987 |
| Win rate | 58% | 55% | 51% |
| Avg R (after costs) | -0.02 | -0.03 | -0.09 |
| Profit factor | 0.89 | 0.83 | 0.59 |

**Walk-forward:** 11 windows, Sharpe -0.42, return -30.4%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -31.8%, 95th-percentile -45.0%, worst -55.8%.
**Deflated Sharpe:** 0.02 probability the edge is real after 22 trials.
**2020:** return -7.4%, max DD -28.7%, 267 trades (in-sample).
**2022:** return -18.3%, max DD -22.0%, 244 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -7.4%, max drawdown -28.7%.
- 2022: return -18.3%, max drawdown -22.0%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.02 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.09).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -17.8% | -26.4% | -25.5% |
| Sharpe | -0.27 | -0.88 | -0.79 |
| Max drawdown | -29.3% | -34.2% | -35.6% |
| Trades | 424 | 286 | 251 |
| Win rate | 46% | 41% | 42% |
| Avg R (after costs) | -0.04 | -0.11 | -0.11 |
| Profit factor | 0.87 | 0.76 | 0.72 |

**Walk-forward:** 11 windows, Sharpe -0.47, return -26.1%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -30.5%, 95th-percentile -44.3%, worst -53.7%.
**Deflated Sharpe:** 0.02 probability the edge is real after 22 trials.
**2020:** return -19.1%, max DD -20.7%, 76 trades (in-sample).
**2022:** return +5.3%, max DD -9.6%, 80 trades (in-sample).
**Market condition that breaks it:** uptrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -19.1%, max drawdown -20.7%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.02 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: uptrend/high-vol (avg R -0.12).
