# Deep research report

- Runs analysed: **191**
- Candidates per run: ~124
- Cumulative candidates evaluated: **23,612**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-19 17:42:08+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2572** (min 0.1681, max 0.4476, over 191 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 31.7% | 30.4% | -15.1% | 0.137 | 0.202 | 2092 | 0 |
| `sma_trend_vol_filter` | 23.7% | 22.0% | -9.2% | 0.106 | 0.503 | 5961 | 0 |
| `sma_trend_efficiency` | 22.1% | 21.8% | -12.9% | 0.218 | 0.411 | 2919 | 0 |
| `ema_trend` | 18.7% | 17.0% | -14.1% | 0.105 | 0.155 | 1137 | 0 |
| `sma_trend_confirm` | 14.4% | 13.5% | -14.9% | 0.085 | 0.143 | 1432 | 0 |
| `ema_trend_regime` | 14.9% | 13.5% | -10.0% | 0.049 | 0.130 | 1339 | 0 |
| `sma_trend_slope` | 13.8% | 13.3% | -12.9% | 0.094 | 0.151 | 2168 | 0 |
| `sma_trend_fast_slow` | 13.8% | 12.6% | -15.6% | 0.111 | 0.187 | 2158 | 0 |
| `donchian_trend` | 5.2% | 4.6% | -3.9% | 0.301 | 0.429 | 506 | 0 |
| `donchian_trend_vol_filter` | 3.9% | 3.5% | -2.5% | 0.094 | 0.315 | 387 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 191 | 191 | 43.7% | 23.2% | 0.178 | 9.3 |
| `sma_trend_period200` | 191 | 191 | 42.0% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 191 | 191 | 41.1% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 191 | 191 | 39.9% | 25.7% | 0.101 | 9.3 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 191 | 191 | 39.6% | 25.5% | 0.375 | 8.5 |
| `sma_trend_period100` | 191 | 191 | 38.5% | 17.9% | 0.057 | 9.1 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 191 | 191 | 38.2% | 25.0% | 0.087 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 191 | 191 | 38.2% | 18.0% | 0.366 | 9.6 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 191 | 191 | 38.0% | 24.5% | 0.377 | 9.3 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 188 | 188 | 36.6% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 191/191 runs (mean holdout 43.7%, worst 23.2%, mean DSR 0.178)
- KEEP: `sma_trend_period200` was positive in 191/191 runs (mean holdout 42.0%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 191/191 runs (mean holdout 41.1%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 191/191 runs (mean holdout 39.9%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 191/191 runs (mean holdout 39.6%, worst 25.5%, mean DSR 0.375)
- FAMILY `sma_trend` has the best median holdout CAGR (30.4%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (22.0%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (21.8%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (17.0%) - add more parameters to it

