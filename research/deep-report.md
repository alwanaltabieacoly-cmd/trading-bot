# Deep research report

- Runs analysed: **173**
- Candidates per run: ~124
- Cumulative candidates evaluated: **21,380**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-12 19:44:57+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2494** (min 0.1681, max 0.4476, over 173 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 29.6% | 29.2% | -15.3% | 0.137 | 0.202 | 1894 | 0 |
| `sma_trend_efficiency` | 20.6% | 21.1% | -13.0% | 0.218 | 0.411 | 2631 | 0 |
| `sma_trend_vol_filter` | 22.3% | 21.1% | -9.3% | 0.107 | 0.503 | 5435 | 0 |
| `ema_trend` | 17.1% | 16.2% | -14.3% | 0.105 | 0.155 | 1029 | 0 |
| `ema_trend_regime` | 13.7% | 12.9% | -10.1% | 0.049 | 0.130 | 1213 | 0 |
| `sma_trend_slope` | 12.6% | 12.5% | -13.0% | 0.094 | 0.151 | 1952 | 0 |
| `sma_trend_confirm` | 12.9% | 12.0% | -15.1% | 0.085 | 0.143 | 1288 | 0 |
| `sma_trend_fast_slow` | 12.6% | 11.8% | -15.7% | 0.111 | 0.187 | 1942 | 0 |
| `donchian_trend` | 4.9% | 3.8% | -3.9% | 0.301 | 0.429 | 452 | 0 |
| `donchian_trend_vol_filter` | 3.6% | 3.3% | -2.6% | 0.095 | 0.315 | 351 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 173 | 173 | 41.1% | 23.2% | 0.179 | 9.2 |
| `sma_trend_period200` | 173 | 173 | 40.0% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 173 | 173 | 39.1% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 173 | 173 | 37.8% | 25.7% | 0.101 | 9.3 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 173 | 173 | 37.5% | 25.5% | 0.376 | 8.4 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 173 | 173 | 36.3% | 25.0% | 0.087 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 173 | 173 | 35.4% | 24.5% | 0.381 | 9.4 |
| `sma_trend_period100` | 173 | 173 | 35.0% | 17.9% | 0.058 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 170 | 170 | 35.0% | 26.2% | 0.137 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 173 | 173 | 34.7% | 18.0% | 0.375 | 9.6 |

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

- KEEP: `sma_trend_period50` was positive in 173/173 runs (mean holdout 41.1%, worst 23.2%, mean DSR 0.179)
- KEEP: `sma_trend_period200` was positive in 173/173 runs (mean holdout 40.0%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 173/173 runs (mean holdout 39.1%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 173/173 runs (mean holdout 37.8%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 173/173 runs (mean holdout 37.5%, worst 25.5%, mean DSR 0.376)
- FAMILY `sma_trend` has the best median holdout CAGR (29.2%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (21.1%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (21.1%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (16.2%) - add more parameters to it

