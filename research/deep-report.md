# Deep research report

- Runs analysed: **225**
- Candidates per run: ~124
- Cumulative candidates evaluated: **27,828**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-28 01:13:00+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2682** (min 0.1681, max 0.4476, over 225 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 36.1% | 33.3% | -14.8% | 0.136 | 0.202 | 2466 | 0 |
| `sma_trend_vol_filter` | 26.5% | 23.8% | -9.0% | 0.105 | 0.503 | 6947 | 0 |
| `sma_trend_efficiency` | 24.9% | 23.4% | -12.8% | 0.217 | 0.411 | 3463 | 0 |
| `ema_trend` | 21.7% | 19.3% | -13.9% | 0.105 | 0.155 | 1341 | 0 |
| `sma_trend_confirm` | 17.5% | 16.4% | -14.6% | 0.085 | 0.143 | 1704 | 0 |
| `sma_trend_slope` | 16.3% | 15.1% | -12.7% | 0.094 | 0.151 | 2576 | 0 |
| `ema_trend_regime` | 17.1% | 15.0% | -9.7% | 0.049 | 0.130 | 1577 | 0 |
| `sma_trend_fast_slow` | 16.1% | 13.7% | -15.4% | 0.111 | 0.187 | 2566 | 0 |
| `donchian_trend` | 5.8% | 4.7% | -3.8% | 0.300 | 0.429 | 608 | 0 |
| `donchian_trend_vol_filter` | 4.3% | 3.8% | -2.4% | 0.092 | 0.315 | 455 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 225 | 225 | 49.1% | 23.2% | 0.176 | 9.4 |
| `sma_trend_period100` | 225 | 225 | 46.3% | 17.9% | 0.056 | 9.2 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 225 | 225 | 45.9% | 18.0% | 0.353 | 9.7 |
| `sma_trend_period200` | 225 | 225 | 45.9% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 225 | 225 | 44.9% | 27.4% | 0.345 | 8.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 225 | 225 | 44.2% | 24.5% | 0.371 | 9.3 |
| `sma_trend_period175` | 225 | 225 | 44.0% | 25.7% | 0.100 | 9.4 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 225 | 225 | 43.7% | 25.5% | 0.374 | 8.5 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 225 | 225 | 41.8% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 222 | 222 | 39.6% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 225/225 runs (mean holdout 49.1%, worst 23.2%, mean DSR 0.176)
- KEEP: `sma_trend_period100` was positive in 225/225 runs (mean holdout 46.3%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` was positive in 225/225 runs (mean holdout 45.9%, worst 18.0%, mean DSR 0.353)
- KEEP: `sma_trend_period200` was positive in 225/225 runs (mean holdout 45.9%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 225/225 runs (mean holdout 44.9%, worst 27.4%, mean DSR 0.345)
- FAMILY `sma_trend` has the best median holdout CAGR (33.3%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (23.8%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (23.4%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (19.3%) - add more parameters to it

