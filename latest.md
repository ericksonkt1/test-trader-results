# Strategist report — 2026-12-07

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-07, 984 tickers with usable history, earnings dates for 984
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 822, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-04-01 · Out-of-sample: 2024-04-02 → 2026-12-07
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 15/25 | 0.38 | 0.51 | 135 | +0.05 | FAIL |
| 2 | pullback_regime | 10/25 | -0.19 | 0.18 | 759 | -0.01 | FAIL |
| 3 | volume_breakout | 9/25 | -0.11 | 0.21 | 506 | -0.01 | FAIL |
| 4 | pullback_reversion | 9/25 | -0.70 | 0.04 | 948 | -0.03 | FAIL |
| 5 | earnings_drift | 9/25 | -0.82 | 0.02 | 283 | -0.10 | FAIL |

## insider_cluster — FAIL (15/25)

**Thesis:** Several officers/directors buying their own stock on the open market within days signals undervaluation; thinly covered small caps price it in slowly.
**Who's on the other side:** Sellers without the insiders' information; analysts slow to notice.

**Rules:** ENTRY: on a Form 4 filing date, >= 2 distinct Directors/Officers have filed open-market buys in the last 10 days totalling >= $100,000 (first crossing) -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"min_insiders": 2, "window_days": 10, "min_value": 100000, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -8.1% | +6.4% | +0.5% |
| Sharpe | -0.15 | 0.38 | 0.06 |
| Max drawdown | -16.3% | -7.1% | -13.5% |
| Trades | 257 | 135 | 138 |
| Win rate | 42% | 45% | 33% |
| Avg R (after costs) | -0.03 | +0.05 | +0.01 |
| Profit factor | 0.87 | 1.20 | 1.01 |

**Walk-forward:** 11 windows, Sharpe -0.03, return -1.7%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -5.8%, 95th-percentile -11.2%, worst -16.1%.
**Deflated Sharpe:** 0.51 probability the edge is real after 22 trials.
**2020:** return -7.5%, max DD -15.5%, 67 trades (in-sample).
**2022:** return -1.2%, max DD -5.7%, 49 trades (in-sample).
**Market condition that breaks it:** downtrend/low-vol

Score: OOS Sharpe 2 · Deflated Sharpe 2 · Max DD 5 · Trade count 4 · Edge after costs 2 = **15/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge more than halves with worse fills/timing.
- 2020: return -7.5%, max drawdown -15.5%.
- 2022: return -1.2%, max drawdown -5.7%.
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
| Total return | -24.8% | -7.7% | -46.2% |
| Sharpe | -0.48 | -0.19 | -1.61 |
| Max drawdown | -29.9% | -23.8% | -47.3% |
| Trades | 896 | 759 | 785 |
| Win rate | 59% | 59% | 53% |
| Avg R (after costs) | -0.03 | -0.01 | -0.08 |
| Profit factor | 0.82 | 0.95 | 0.63 |

**Walk-forward:** 11 windows, Sharpe -0.38, return -22.8%, 27% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -17.1%, 95th-percentile -31.9%, worst -46.9%.
**Deflated Sharpe:** 0.18 probability the edge is real after 22 trials.
**2020:** return -9.0%, max DD -21.5%, 171 trades (in-sample).
**2022:** return -9.9%, max DD -10.5%, 49 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 84% of out-of-sample days.
**Market condition that breaks it:** uptrend/low-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -9.0%, max drawdown -21.5%.
- 2022: return -9.9%, max drawdown -10.5%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.18 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: uptrend/low-vol (avg R -0.04).

## volume_breakout — FAIL (9/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 50-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 50, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -19.9% | -9.4% | -25.7% |
| Sharpe | -0.06 | -0.11 | -0.50 |
| Max drawdown | -53.0% | -33.5% | -33.6% |
| Trades | 939 | 506 | 511 |
| Win rate | 45% | 45% | 40% |
| Avg R (after costs) | -0.01 | -0.01 | -0.06 |
| Profit factor | 0.94 | 0.93 | 0.86 |

**Walk-forward:** 11 windows, Sharpe -0.43, return -50.5%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -24.1%, 95th-percentile -40.8%, worst -56.6%.
**Deflated Sharpe:** 0.21 probability the edge is real after 22 trials.
**2020:** return -18.0%, max DD -29.7%, 179 trades (in-sample).
**2022:** return -33.4%, max DD -33.7%, 169 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -18.0%, max drawdown -29.7%.
- 2022: return -33.4%, max drawdown -33.7%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.21 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.21).

## pullback_reversion — FAIL (9/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 5 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 5, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -28.5% | -23.9% | -54.6% |
| Sharpe | -0.42 | -0.70 | -1.97 |
| Max drawdown | -36.6% | -34.6% | -54.8% |
| Trades | 1508 | 948 | 988 |
| Win rate | 58% | 56% | 52% |
| Avg R (after costs) | -0.02 | -0.03 | -0.09 |
| Profit factor | 0.88 | 0.85 | 0.60 |

**Walk-forward:** 11 windows, Sharpe -0.36, return -27.1%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -27.7%, 95th-percentile -42.1%, worst -55.3%.
**Deflated Sharpe:** 0.04 probability the edge is real after 22 trials.
**2020:** return -8.7%, max DD -28.6%, 265 trades (in-sample).
**2022:** return -18.9%, max DD -22.0%, 245 trades (in-sample).
**Market condition that breaks it:** uptrend/low-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -8.7%, max drawdown -28.6%.
- 2022: return -18.9%, max drawdown -22.0%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.04 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: uptrend/low-vol (avg R -0.05).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -17.5% | -24.9% | -24.7% |
| Sharpe | -0.26 | -0.82 | -0.76 |
| Max drawdown | -28.9% | -34.2% | -35.6% |
| Trades | 426 | 283 | 249 |
| Win rate | 46% | 42% | 43% |
| Avg R (after costs) | -0.04 | -0.10 | -0.11 |
| Profit factor | 0.87 | 0.77 | 0.73 |

**Walk-forward:** 11 windows, Sharpe -0.40, return -23.5%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -28.6%, 95th-percentile -43.0%, worst -54.9%.
**Deflated Sharpe:** 0.02 probability the edge is real after 22 trials.
**2020:** return -19.5%, max DD -21.1%, 77 trades (in-sample).
**2022:** return +5.4%, max DD -9.5%, 80 trades (in-sample).
**Market condition that breaks it:** uptrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -19.5%, max drawdown -21.1%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.02 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: uptrend/high-vol (avg R -0.12).
