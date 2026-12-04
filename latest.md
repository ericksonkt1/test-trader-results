# Strategist report — 2026-12-03

- Data: Yahoo Finance via yfinance (adjusted daily bars), 2018-01-02 → 2026-12-03, 985 tickers with usable history, earnings dates for 985
- Insider data (SEC Form 4 data sets): {"quarters": 35, "missing": ["2026q4_form345.zip"], "tickers": 820, "last_filing": "2026-09-30"}
- In-sample: 2018-12-31 → 2024-03-28 · Out-of-sample: 2024-04-01 → 2026-12-03
- Variants tested tonight (counted for deflated Sharpe): 22
- Costs: 15 bps slippage per side, $0 commission · Capital $10,000 · risk 1.0%/trade
- Pass bar: score ≥ 18/25, ≥ 30 OOS trades, positive OOS expectancy, positive under stress

## Ranking (by out-of-sample strength)

| # | Strategy | Score | OOS Sharpe | DSR | OOS trades | Avg R | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | insider_cluster | 14/25 | 0.37 | 0.48 | 135 | +0.05 | FAIL |
| 2 | pullback_reversion | 10/25 | -0.14 | 0.19 | 864 | -0.01 | FAIL |
| 3 | pullback_regime | 10/25 | -0.17 | 0.17 | 758 | -0.01 | FAIL |
| 4 | volume_breakout | 9/25 | -0.61 | 0.05 | 514 | -0.07 | FAIL |
| 5 | earnings_drift | 9/25 | -0.87 | 0.02 | 282 | -0.10 | FAIL |

## insider_cluster — FAIL (14/25)

**Thesis:** Several officers/directors buying their own stock on the open market within days signals undervaluation; thinly covered small caps price it in slowly.
**Who's on the other side:** Sellers without the insiders' information; analysts slow to notice.

**Rules:** ENTRY: on a Form 4 filing date, >= 2 distinct Directors/Officers have filed open-market buys in the last 10 days totalling >= $100,000 (first crossing) -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"min_insiders": 2, "window_days": 10, "min_value": 100000, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -8.0% | +6.3% | +1.3% |
| Sharpe | -0.15 | 0.37 | 0.11 |
| Max drawdown | -16.3% | -7.1% | -12.7% |
| Trades | 257 | 135 | 137 |
| Win rate | 42% | 45% | 34% |
| Avg R (after costs) | -0.03 | +0.05 | +0.02 |
| Profit factor | 0.87 | 1.20 | 1.04 |

**Walk-forward:** 11 windows, Sharpe -0.03, return -1.7%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -5.8%, 95th-percentile -11.2%, worst -16.1%.
**Deflated Sharpe:** 0.48 probability the edge is real after 22 trials.
**2020:** return -7.5%, max DD -15.5%, 67 trades (in-sample).
**2022:** return -1.2%, max DD -5.7%, 49 trades (in-sample).
**Market condition that breaks it:** downtrend/low-vol

Score: OOS Sharpe 2 · Deflated Sharpe 1 · Max DD 5 · Trade count 4 · Edge after costs 2 = **14/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge more than halves with worse fills/timing.
- 2020: return -7.5%, max drawdown -15.5%.
- 2022: return -1.2%, max drawdown -5.7%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.48 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/low-vol (avg R -0.53).

## pullback_reversion — FAIL (10/25)

**Thesis:** Sharp 2-day selloffs in healthy uptrends are forced/emotional selling that reverts within days.
**Who's on the other side:** Panic sellers and stop-loss cascades.

**Rules:** ENTRY: close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -29.2% | -6.9% | -51.9% |
| Sharpe | -0.43 | -0.14 | -1.82 |
| Max drawdown | -37.7% | -28.7% | -53.2% |
| Trades | 1398 | 864 | 892 |
| Win rate | 60% | 59% | 53% |
| Avg R (after costs) | -0.02 | -0.01 | -0.09 |
| Profit factor | 0.87 | 0.95 | 0.60 |

**Walk-forward:** 11 windows, Sharpe -0.33, return -25.1%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -17.9%, 95th-percentile -30.8%, worst -42.8%.
**Deflated Sharpe:** 0.19 probability the edge is real after 22 trials.
**2020:** return -9.3%, max DD -29.3%, 249 trades (in-sample).
**2022:** return -17.6%, max DD -21.1%, 231 trades (in-sample).
**Market condition that breaks it:** uptrend/low-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -9.3%, max drawdown -29.3%.
- 2022: return -17.6%, max drawdown -21.1%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.19 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: uptrend/low-vol (avg R -0.03).

## pullback_regime — FAIL (10/25)

**Thesis:** Same 2-day selloff reversion in uptrending stocks, but only while the small-cap market (IJR) is above its 200-day SMA; dips in a falling market keep falling.
**Who's on the other side:** Panic sellers and stop-loss cascades in an otherwise healthy market.

**Rules:** ENTRY: IJR close > IJR 200SMA and close > 200SMA and RSI(2) < 5 -> buy-limit next open at <= signal close. STOP: entry - 2.5 x ATR(14). EXIT: close > 5SMA (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.5 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"rsi_max": 5, "max_hold": 10, "stop_atr": 2.5}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -25.1% | -7.1% | -45.1% |
| Sharpe | -0.49 | -0.17 | -1.56 |
| Max drawdown | -31.5% | -23.2% | -47.0% |
| Trades | 900 | 758 | 785 |
| Win rate | 59% | 59% | 53% |
| Avg R (after costs) | -0.03 | -0.01 | -0.08 |
| Profit factor | 0.82 | 0.95 | 0.64 |

**Walk-forward:** 11 windows, Sharpe -0.35, return -21.4%, 27% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -16.4%, 95th-percentile -29.6%, worst -40.7%.
**Deflated Sharpe:** 0.17 probability the edge is real after 22 trials.
**2020:** return -6.9%, max DD -20.1%, 172 trades (in-sample).
**2022:** return -12.3%, max DD -12.9%, 48 trades (in-sample).
**Market gate (IJR > 200SMA) open:** 55% of in-sample days, 84% of out-of-sample days.
**Market condition that breaks it:** uptrend/low-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 2 · Trade count 5 · Edge after costs 1 = **10/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -6.9%, max drawdown -20.1%.
- 2022: return -12.3%, max drawdown -12.9%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.17 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: uptrend/low-vol (avg R -0.04).

## volume_breakout — FAIL (9/25)

**Thesis:** New highs on 1.5x+ volume in an uptrend signal fresh demand.
**Who's on the other side:** Holders selling at 'resistance' and short-term faders.

**Rules:** ENTRY: close > prior 20-day high, volume >= 1.5x 50-day avg, close > 200SMA, 50SMA > 200SMA -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"lookback": 20, "vol_mult": 1.5, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -13.2% | -29.8% | -28.6% |
| Sharpe | 0.01 | -0.61 | -0.57 |
| Max drawdown | -50.4% | -32.9% | -38.4% |
| Trades | 949 | 514 | 520 |
| Win rate | 46% | 42% | 39% |
| Avg R (after costs) | +0.00 | -0.07 | -0.08 |
| Profit factor | 0.96 | 0.82 | 0.84 |

**Walk-forward:** 11 windows, Sharpe -0.46, return -54.1%, 36% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -36.0%, 95th-percentile -53.8%, worst -66.4%.
**Deflated Sharpe:** 0.05 probability the edge is real after 22 trials.
**2020:** return -20.7%, max DD -31.2%, 185 trades (in-sample).
**2022:** return -27.4%, max DD -29.5%, 176 trades (in-sample).
**Market condition that breaks it:** downtrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -20.7%, max drawdown -31.2%.
- 2022: return -27.4%, max drawdown -29.5%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.05 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: downtrend/high-vol (avg R -0.30).

## earnings_drift — FAIL (9/25)

**Thesis:** Strong post-earnings gaps that hold on heavy volume keep drifting as the market under-reacts.
**Who's on the other side:** Slow-to-update holders and analysts; sellers taking quick profits.

**Rules:** ENTRY: on the earnings reaction day, gap up >= 3%, close > open, volume >= 2.0x 50-day avg -> buy-limit next open at <= signal close +1%. STOP: entry - 2.0 x ATR(14). EXIT: close below 10-day low (next open) or after 10 sessions.

**Sizing:** shares = (equity × 1%) ÷ stop distance (2.0 × ATR14), capped at 25% of equity and available cash. Max 6 open positions.

**Chosen variant (best in-sample):** `{"gap_min": 0.03, "vol_mult": 2.0, "max_hold": 10, "stop_atr": 2.0, "exit_low": 10}`

| | In-sample | Out-of-sample | OOS stress (2× slip, 1 bar late) |
|---|---|---|---|
| Total return | -19.6% | -25.9% | -25.3% |
| Sharpe | -0.31 | -0.87 | -0.79 |
| Max drawdown | -30.5% | -34.1% | -35.5% |
| Trades | 424 | 282 | 248 |
| Win rate | 46% | 42% | 42% |
| Avg R (after costs) | -0.05 | -0.10 | -0.11 |
| Profit factor | 0.85 | 0.77 | 0.73 |

**Walk-forward:** 11 windows, Sharpe -0.45, return -24.7%, 45% of windows profitable.
**Monte Carlo (1,000 resamples of OOS trades):** median drawdown -29.3%, 95th-percentile -43.1%, worst -51.2%.
**Deflated Sharpe:** 0.02 probability the edge is real after 22 trials.
**2020:** return -20.8%, max DD -22.3%, 77 trades (in-sample).
**2022:** return +5.1%, max DD -9.7%, 80 trades (in-sample).
**Market condition that breaks it:** uptrend/high-vol

Score: OOS Sharpe 1 · Deflated Sharpe 1 · Max DD 1 · Trade count 5 · Edge after costs 1 = **9/25**

**WHY THIS COULD FAIL**
- Survivorship bias: the universe is today's index members, so delisted losers are missing and results are flattered.
- Float and market-cap filters aren't applied point in time in the backtest. The live Scout applies them from Robinhood fundamentals.
- Edge disappears with double slippage + one bar late, so it's too fill-sensitive.
- 2020: return -20.8%, max drawdown -22.3%.
- Fewer than 60% of walk-forward windows were profitable.
- Deflated Sharpe 0.02 < 0.95 after counting 22 variants tried, so it could be luck.
- Weakest regime: uptrend/high-vol (avg R -0.12).
