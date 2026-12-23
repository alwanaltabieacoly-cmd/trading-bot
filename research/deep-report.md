# Deep research report

- Runs analysed: **208**
- Candidates per run: ~124
- Cumulative candidates evaluated: **25,720**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-23 23:03:00+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2627** (min 0.1681, max 0.4476, over 208 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 33.8% | 31.5% | -15.0% | 0.137 | 0.202 | 2279 | 0 |
| `sma_trend_vol_filter` | 25.1% | 22.9% | -9.1% | 0.106 | 0.503 | 6454 | 0 |
| `sma_trend_efficiency` | 23.5% | 22.6% | -12.8% | 0.218 | 0.411 | 3191 | 0 |
| `ema_trend` | 20.2% | 17.8% | -14.0% | 0.105 | 0.155 | 1239 | 0 |
| `sma_trend_confirm` | 15.9% | 15.2% | -14.7% | 0.085 | 0.143 | 1568 | 0 |
| `sma_trend_slope` | 15.0% | 14.4% | -12.8% | 0.094 | 0.151 | 2372 | 0 |
| `ema_trend_regime` | 16.1% | 14.3% | -9.8% | 0.049 | 0.130 | 1458 | 0 |
| `sma_trend_fast_slow` | 14.9% | 13.3% | -15.5% | 0.111 | 0.187 | 2362 | 0 |
| `donchian_trend` | 5.5% | 4.7% | -3.8% | 0.300 | 0.429 | 557 | 0 |
| `donchian_trend_vol_filter` | 4.1% | 3.7% | -2.5% | 0.093 | 0.315 | 421 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 208 | 208 | 46.3% | 23.2% | 0.177 | 9.4 |
| `sma_trend_period200` | 208 | 208 | 43.8% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 208 | 208 | 42.9% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period100` | 208 | 208 | 42.2% | 17.9% | 0.056 | 9.2 |
| `sma_trend_period175` | 208 | 208 | 41.9% | 25.7% | 0.101 | 9.4 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 208 | 208 | 41.8% | 18.0% | 0.359 | 9.6 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 208 | 208 | 41.7% | 25.5% | 0.374 | 8.5 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 208 | 208 | 40.9% | 24.5% | 0.373 | 9.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 208 | 208 | 39.9% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 205 | 205 | 38.1% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 208/208 runs (mean holdout 46.3%, worst 23.2%, mean DSR 0.177)
- KEEP: `sma_trend_period200` was positive in 208/208 runs (mean holdout 43.8%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 208/208 runs (mean holdout 42.9%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period100` was positive in 208/208 runs (mean holdout 42.2%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_period175` was positive in 208/208 runs (mean holdout 41.9%, worst 25.7%, mean DSR 0.101)
- FAMILY `sma_trend` has the best median holdout CAGR (31.5%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (22.9%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (22.6%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (17.8%) - add more parameters to it

