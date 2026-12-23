# Deep research report

- Runs analysed: **207**
- Candidates per run: ~124
- Cumulative candidates evaluated: **25,596**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-23 17:24:42+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2624** (min 0.1681, max 0.4476, over 207 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 33.7% | 31.4% | -15.0% | 0.137 | 0.202 | 2268 | 0 |
| `sma_trend_vol_filter` | 25.0% | 22.9% | -9.1% | 0.106 | 0.503 | 6425 | 0 |
| `sma_trend_efficiency` | 23.4% | 22.5% | -12.8% | 0.218 | 0.411 | 3175 | 0 |
| `ema_trend` | 20.1% | 17.8% | -14.0% | 0.105 | 0.155 | 1233 | 0 |
| `sma_trend_confirm` | 15.8% | 15.2% | -14.7% | 0.085 | 0.143 | 1560 | 0 |
| `sma_trend_slope` | 14.9% | 14.3% | -12.8% | 0.094 | 0.151 | 2360 | 0 |
| `ema_trend_regime` | 16.0% | 14.2% | -9.8% | 0.049 | 0.130 | 1451 | 0 |
| `sma_trend_fast_slow` | 14.8% | 13.2% | -15.5% | 0.111 | 0.187 | 2350 | 0 |
| `donchian_trend` | 5.5% | 4.7% | -3.8% | 0.300 | 0.429 | 554 | 0 |
| `donchian_trend_vol_filter` | 4.1% | 3.7% | -2.5% | 0.093 | 0.315 | 419 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 207 | 207 | 46.2% | 23.2% | 0.177 | 9.3 |
| `sma_trend_period200` | 207 | 207 | 43.7% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 207 | 207 | 42.8% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period100` | 207 | 207 | 42.0% | 17.9% | 0.056 | 9.2 |
| `sma_trend_period175` | 207 | 207 | 41.8% | 25.7% | 0.101 | 9.4 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 207 | 207 | 41.6% | 18.0% | 0.359 | 9.6 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 207 | 207 | 41.5% | 25.5% | 0.374 | 8.5 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 207 | 207 | 40.7% | 24.5% | 0.374 | 9.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 207 | 207 | 39.8% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 204 | 204 | 38.0% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 207/207 runs (mean holdout 46.2%, worst 23.2%, mean DSR 0.177)
- KEEP: `sma_trend_period200` was positive in 207/207 runs (mean holdout 43.7%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 207/207 runs (mean holdout 42.8%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period100` was positive in 207/207 runs (mean holdout 42.0%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_period175` was positive in 207/207 runs (mean holdout 41.8%, worst 25.7%, mean DSR 0.101)
- FAMILY `sma_trend` has the best median holdout CAGR (31.4%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (22.9%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (22.5%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (17.8%) - add more parameters to it

