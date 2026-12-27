# Deep research report

- Runs analysed: **224**
- Candidates per run: ~124
- Cumulative candidates evaluated: **27,704**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-27 20:45:53+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2679** (min 0.1681, max 0.4476, over 224 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 35.9% | 33.2% | -14.8% | 0.136 | 0.202 | 2455 | 0 |
| `sma_trend_vol_filter` | 26.4% | 23.7% | -9.0% | 0.105 | 0.503 | 6918 | 0 |
| `sma_trend_efficiency` | 24.8% | 23.3% | -12.8% | 0.217 | 0.411 | 3447 | 0 |
| `ema_trend` | 21.6% | 19.2% | -13.9% | 0.105 | 0.155 | 1335 | 0 |
| `sma_trend_confirm` | 17.4% | 16.3% | -14.6% | 0.085 | 0.143 | 1696 | 0 |
| `sma_trend_slope` | 16.2% | 15.1% | -12.7% | 0.094 | 0.151 | 2564 | 0 |
| `ema_trend_regime` | 17.1% | 14.9% | -9.7% | 0.049 | 0.130 | 1570 | 0 |
| `sma_trend_fast_slow` | 16.0% | 13.7% | -15.4% | 0.111 | 0.187 | 2554 | 0 |
| `donchian_trend` | 5.8% | 4.7% | -3.8% | 0.300 | 0.429 | 605 | 0 |
| `donchian_trend_vol_filter` | 4.3% | 3.8% | -2.4% | 0.092 | 0.315 | 453 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 224 | 224 | 49.0% | 23.2% | 0.176 | 9.4 |
| `sma_trend_period100` | 224 | 224 | 46.1% | 17.9% | 0.056 | 9.2 |
| `sma_trend_period200` | 224 | 224 | 45.8% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 224 | 224 | 45.7% | 18.0% | 0.353 | 9.7 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 224 | 224 | 44.8% | 27.4% | 0.345 | 8.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 224 | 224 | 44.0% | 24.5% | 0.371 | 9.3 |
| `sma_trend_period175` | 224 | 224 | 43.8% | 25.7% | 0.100 | 9.4 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 224 | 224 | 43.6% | 25.5% | 0.374 | 8.5 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 224 | 224 | 41.7% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 221 | 221 | 39.5% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 224/224 runs (mean holdout 49.0%, worst 23.2%, mean DSR 0.176)
- KEEP: `sma_trend_period100` was positive in 224/224 runs (mean holdout 46.1%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_period200` was positive in 224/224 runs (mean holdout 45.8%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` was positive in 224/224 runs (mean holdout 45.7%, worst 18.0%, mean DSR 0.353)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 224/224 runs (mean holdout 44.8%, worst 27.4%, mean DSR 0.345)
- FAMILY `sma_trend` has the best median holdout CAGR (33.2%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (23.7%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (23.3%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (19.2%) - add more parameters to it

