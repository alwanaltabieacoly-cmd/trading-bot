# Deep research report

- Runs analysed: **230**
- Candidates per run: ~124
- Cumulative candidates evaluated: **28,448**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-29 18:54:46+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2697** (min 0.1681, max 0.4476, over 230 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 36.7% | 33.7% | -14.8% | 0.136 | 0.202 | 2521 | 0 |
| `sma_trend_vol_filter` | 26.9% | 24.0% | -8.9% | 0.105 | 0.503 | 7092 | 0 |
| `sma_trend_efficiency` | 25.3% | 23.6% | -12.8% | 0.217 | 0.411 | 3543 | 0 |
| `ema_trend` | 22.1% | 19.6% | -13.8% | 0.105 | 0.155 | 1371 | 0 |
| `sma_trend_confirm` | 17.9% | 16.7% | -14.5% | 0.085 | 0.143 | 1744 | 0 |
| `ema_trend_regime` | 17.5% | 15.4% | -9.7% | 0.049 | 0.130 | 1612 | 0 |
| `sma_trend_slope` | 16.6% | 15.3% | -12.6% | 0.094 | 0.151 | 2636 | 0 |
| `sma_trend_fast_slow` | 16.4% | 13.8% | -15.4% | 0.110 | 0.187 | 2626 | 0 |
| `donchian_trend` | 5.9% | 4.8% | -3.8% | 0.300 | 0.429 | 623 | 0 |
| `donchian_trend_vol_filter` | 4.4% | 3.9% | -2.4% | 0.092 | 0.315 | 465 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 230 | 230 | 49.9% | 23.2% | 0.176 | 9.4 |
| `sma_trend_period100` | 230 | 230 | 47.4% | 17.9% | 0.056 | 9.3 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 230 | 230 | 46.9% | 18.0% | 0.351 | 9.7 |
| `sma_trend_period200` | 230 | 230 | 46.5% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 230 | 230 | 45.4% | 27.4% | 0.345 | 8.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 230 | 230 | 45.0% | 24.5% | 0.370 | 9.3 |
| `sma_trend_period175` | 230 | 230 | 44.5% | 25.7% | 0.100 | 9.4 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 230 | 230 | 44.2% | 25.5% | 0.374 | 8.5 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 230 | 230 | 42.3% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 227 | 227 | 40.0% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 230/230 runs (mean holdout 49.9%, worst 23.2%, mean DSR 0.176)
- KEEP: `sma_trend_period100` was positive in 230/230 runs (mean holdout 47.4%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` was positive in 230/230 runs (mean holdout 46.9%, worst 18.0%, mean DSR 0.351)
- KEEP: `sma_trend_period200` was positive in 230/230 runs (mean holdout 46.5%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 230/230 runs (mean holdout 45.4%, worst 27.4%, mean DSR 0.345)
- FAMILY `sma_trend` has the best median holdout CAGR (33.7%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (24.0%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (23.6%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (19.6%) - add more parameters to it

