# Deep research report

- Runs analysed: **216**
- Candidates per run: ~124
- Cumulative candidates evaluated: **26,712**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-26 00:06:01+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2655** (min 0.1681, max 0.4476, over 216 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 34.9% | 32.4% | -14.9% | 0.137 | 0.202 | 2367 | 0 |
| `sma_trend_vol_filter` | 25.7% | 23.4% | -9.0% | 0.105 | 0.503 | 6686 | 0 |
| `sma_trend_efficiency` | 24.2% | 23.0% | -12.8% | 0.218 | 0.411 | 3319 | 0 |
| `ema_trend` | 20.9% | 18.5% | -13.9% | 0.105 | 0.155 | 1287 | 0 |
| `sma_trend_confirm` | 16.7% | 16.0% | -14.6% | 0.085 | 0.143 | 1632 | 0 |
| `sma_trend_slope` | 15.6% | 14.7% | -12.7% | 0.094 | 0.151 | 2468 | 0 |
| `ema_trend_regime` | 16.6% | 14.4% | -9.8% | 0.049 | 0.130 | 1514 | 0 |
| `sma_trend_fast_slow` | 15.4% | 13.5% | -15.5% | 0.111 | 0.187 | 2458 | 0 |
| `donchian_trend` | 5.7% | 4.7% | -3.8% | 0.300 | 0.429 | 581 | 0 |
| `donchian_trend_vol_filter` | 4.2% | 3.7% | -2.5% | 0.093 | 0.315 | 437 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 216 | 216 | 47.7% | 23.2% | 0.177 | 9.4 |
| `sma_trend_period200` | 216 | 216 | 44.8% | 28.1% | 0.129 | 9.0 |
| `sma_trend_period100` | 216 | 216 | 44.2% | 17.9% | 0.056 | 9.2 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 216 | 216 | 43.8% | 18.0% | 0.356 | 9.7 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 216 | 216 | 43.8% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 216 | 216 | 42.9% | 25.7% | 0.101 | 9.4 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 216 | 216 | 42.7% | 25.5% | 0.374 | 8.5 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 216 | 216 | 42.5% | 24.5% | 0.372 | 9.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 216 | 216 | 40.8% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 213 | 213 | 38.8% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 216/216 runs (mean holdout 47.7%, worst 23.2%, mean DSR 0.177)
- KEEP: `sma_trend_period200` was positive in 216/216 runs (mean holdout 44.8%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_period100` was positive in 216/216 runs (mean holdout 44.2%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` was positive in 216/216 runs (mean holdout 43.8%, worst 18.0%, mean DSR 0.356)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 216/216 runs (mean holdout 43.8%, worst 27.4%, mean DSR 0.345)
- FAMILY `sma_trend` has the best median holdout CAGR (32.4%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (23.4%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (23.0%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (18.5%) - add more parameters to it

