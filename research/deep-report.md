# Deep research report

- Runs analysed: **226**
- Candidates per run: ~124
- Cumulative candidates evaluated: **27,952**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-28 08:14:01+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2685** (min 0.1681, max 0.4476, over 226 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 36.2% | 33.3% | -14.8% | 0.136 | 0.202 | 2477 | 0 |
| `sma_trend_vol_filter` | 26.6% | 23.8% | -9.0% | 0.105 | 0.503 | 6976 | 0 |
| `sma_trend_efficiency` | 25.0% | 23.4% | -12.8% | 0.217 | 0.411 | 3479 | 0 |
| `ema_trend` | 21.8% | 19.3% | -13.9% | 0.105 | 0.155 | 1347 | 0 |
| `sma_trend_confirm` | 17.6% | 16.4% | -14.6% | 0.085 | 0.143 | 1712 | 0 |
| `sma_trend_slope` | 16.3% | 15.2% | -12.7% | 0.094 | 0.151 | 2588 | 0 |
| `ema_trend_regime` | 17.2% | 15.0% | -9.7% | 0.049 | 0.130 | 1584 | 0 |
| `sma_trend_fast_slow` | 16.1% | 13.7% | -15.4% | 0.111 | 0.187 | 2578 | 0 |
| `donchian_trend` | 5.8% | 4.8% | -3.8% | 0.300 | 0.429 | 611 | 0 |
| `donchian_trend_vol_filter` | 4.3% | 3.8% | -2.4% | 0.092 | 0.315 | 457 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 226 | 226 | 49.3% | 23.2% | 0.176 | 9.4 |
| `sma_trend_period100` | 226 | 226 | 46.5% | 17.9% | 0.056 | 9.2 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 226 | 226 | 46.1% | 18.0% | 0.352 | 9.7 |
| `sma_trend_period200` | 226 | 226 | 46.0% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 226 | 226 | 45.0% | 27.4% | 0.345 | 8.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 226 | 226 | 44.4% | 24.5% | 0.370 | 9.3 |
| `sma_trend_period175` | 226 | 226 | 44.1% | 25.7% | 0.100 | 9.4 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 226 | 226 | 43.8% | 25.5% | 0.374 | 8.5 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 226 | 226 | 41.9% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 223 | 223 | 39.7% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 226/226 runs (mean holdout 49.3%, worst 23.2%, mean DSR 0.176)
- KEEP: `sma_trend_period100` was positive in 226/226 runs (mean holdout 46.5%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` was positive in 226/226 runs (mean holdout 46.1%, worst 18.0%, mean DSR 0.352)
- KEEP: `sma_trend_period200` was positive in 226/226 runs (mean holdout 46.0%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 226/226 runs (mean holdout 45.0%, worst 27.4%, mean DSR 0.345)
- FAMILY `sma_trend` has the best median holdout CAGR (33.3%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (23.8%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (23.4%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (19.3%) - add more parameters to it

