# Deep research report

- Runs analysed: **220**
- Candidates per run: ~124
- Cumulative candidates evaluated: **27,208**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-26 21:55:58+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2669** (min 0.1681, max 0.4476, over 220 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 35.4% | 32.8% | -14.9% | 0.136 | 0.202 | 2411 | 0 |
| `sma_trend_vol_filter` | 26.1% | 23.5% | -9.0% | 0.105 | 0.503 | 6802 | 0 |
| `sma_trend_efficiency` | 24.5% | 23.1% | -12.8% | 0.217 | 0.411 | 3383 | 0 |
| `ema_trend` | 21.3% | 19.0% | -13.9% | 0.105 | 0.155 | 1311 | 0 |
| `sma_trend_confirm` | 17.1% | 16.1% | -14.6% | 0.085 | 0.143 | 1664 | 0 |
| `sma_trend_slope` | 15.9% | 14.9% | -12.7% | 0.094 | 0.151 | 2516 | 0 |
| `ema_trend_regime` | 16.8% | 14.6% | -9.8% | 0.049 | 0.130 | 1542 | 0 |
| `sma_trend_fast_slow` | 15.7% | 13.6% | -15.4% | 0.111 | 0.187 | 2506 | 0 |
| `donchian_trend` | 5.7% | 4.7% | -3.8% | 0.300 | 0.429 | 593 | 0 |
| `donchian_trend_vol_filter` | 4.3% | 3.8% | -2.5% | 0.093 | 0.315 | 445 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 220 | 220 | 48.3% | 23.2% | 0.176 | 9.4 |
| `sma_trend_period200` | 220 | 220 | 45.3% | 28.1% | 0.129 | 9.0 |
| `sma_trend_period100` | 220 | 220 | 45.2% | 17.9% | 0.056 | 9.2 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 220 | 220 | 44.8% | 18.0% | 0.355 | 9.7 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 220 | 220 | 44.3% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 220 | 220 | 43.4% | 25.7% | 0.101 | 9.4 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 220 | 220 | 43.3% | 24.5% | 0.371 | 9.3 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 220 | 220 | 43.2% | 25.5% | 0.374 | 8.5 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 220 | 220 | 41.2% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 217 | 217 | 39.2% | 26.2% | 0.137 | 9.0 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 101 | 6.7% | -3.4% |
| `sma_trend_slope_period150_slope_bars40` | 62 | 12.9% | -2.5% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 49 | 6.6% | -1.4% |
| `sma_trend_confirm_slow_period100_fast_period20` | 33 | 10.1% | -1.2% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 33 | 4.8% | -1.8% |
| `sma_trend_slope_period100_slope_bars10` | 26 | 13.5% | -1.4% |
| `sma_trend_confirm_slow_period150_fast_period50` | 21 | 12.7% | -0.7% |
| `sma_trend_confirm_slow_period100_fast_period50` | 18 | 10.9% | -1.3% |
| `ema_trend_fast50_slow300` | 9 | 8.5% | -2.0% |
| `sma_trend_period400` | 9 | 15.0% | -0.5% |

## What to try next

- KEEP: `sma_trend_period50` was positive in 220/220 runs (mean holdout 48.3%, worst 23.2%, mean DSR 0.176)
- KEEP: `sma_trend_period200` was positive in 220/220 runs (mean holdout 45.3%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_period100` was positive in 220/220 runs (mean holdout 45.2%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` was positive in 220/220 runs (mean holdout 44.8%, worst 18.0%, mean DSR 0.355)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 220/220 runs (mean holdout 44.3%, worst 27.4%, mean DSR 0.345)
- FAMILY `sma_trend` has the best median holdout CAGR (32.8%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (23.5%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (23.1%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (19.0%) - add more parameters to it

