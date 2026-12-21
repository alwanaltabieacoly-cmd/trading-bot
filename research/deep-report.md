# Deep research report

- Runs analysed: **198**
- Candidates per run: ~124
- Cumulative candidates evaluated: **24,480**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-21 02:13:03+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2596** (min 0.1681, max 0.4476, over 198 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 32.6% | 30.9% | -15.0% | 0.137 | 0.202 | 2169 | 0 |
| `sma_trend_vol_filter` | 24.2% | 22.4% | -9.1% | 0.106 | 0.503 | 6164 | 0 |
| `sma_trend_efficiency` | 22.7% | 22.1% | -12.9% | 0.218 | 0.411 | 3031 | 0 |
| `ema_trend` | 19.3% | 17.3% | -14.1% | 0.105 | 0.155 | 1179 | 0 |
| `sma_trend_confirm` | 15.0% | 14.5% | -14.8% | 0.085 | 0.143 | 1488 | 0 |
| `ema_trend_regime` | 15.4% | 13.8% | -9.9% | 0.049 | 0.130 | 1388 | 0 |
| `sma_trend_slope` | 14.3% | 13.8% | -12.8% | 0.094 | 0.151 | 2252 | 0 |
| `sma_trend_fast_slow` | 14.2% | 13.0% | -15.5% | 0.111 | 0.187 | 2242 | 0 |
| `donchian_trend` | 5.4% | 4.6% | -3.9% | 0.300 | 0.429 | 527 | 0 |
| `donchian_trend_vol_filter` | 4.0% | 3.6% | -2.5% | 0.093 | 0.315 | 401 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 198 | 198 | 44.8% | 23.2% | 0.177 | 9.3 |
| `sma_trend_period200` | 198 | 198 | 42.7% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 198 | 198 | 41.8% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 198 | 198 | 40.7% | 25.7% | 0.101 | 9.3 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 198 | 198 | 40.5% | 25.5% | 0.375 | 8.5 |
| `sma_trend_period100` | 198 | 198 | 39.9% | 17.9% | 0.057 | 9.1 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 198 | 198 | 39.5% | 18.0% | 0.363 | 9.6 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 198 | 198 | 39.1% | 24.5% | 0.375 | 9.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 198 | 198 | 38.9% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 195 | 195 | 37.2% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 198/198 runs (mean holdout 44.8%, worst 23.2%, mean DSR 0.177)
- KEEP: `sma_trend_period200` was positive in 198/198 runs (mean holdout 42.7%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 198/198 runs (mean holdout 41.8%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 198/198 runs (mean holdout 40.7%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 198/198 runs (mean holdout 40.5%, worst 25.5%, mean DSR 0.375)
- FAMILY `sma_trend` has the best median holdout CAGR (30.9%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (22.4%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (22.1%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (17.3%) - add more parameters to it

