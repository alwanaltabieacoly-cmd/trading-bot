# Deep research report

- Runs analysed: **148**
- Candidates per run: ~124
- Cumulative candidates evaluated: **18,280**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-11-29 19:19:00+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2331** (min 0.1681, max 0.4476, over 148 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 27.0% | 27.6% | -15.6% | 0.138 | 0.202 | 1619 | 0 |
| `sma_trend_vol_filter` | 20.7% | 19.7% | -9.6% | 0.108 | 0.503 | 4685 | 0 |
| `sma_trend_efficiency` | 19.0% | 19.6% | -13.2% | 0.219 | 0.411 | 2231 | 0 |
| `ema_trend` | 14.9% | 15.1% | -14.6% | 0.105 | 0.155 | 879 | 0 |
| `ema_trend_regime` | 12.2% | 11.7% | -10.4% | 0.049 | 0.130 | 1038 | 0 |
| `sma_trend_slope` | 10.9% | 11.3% | -13.3% | 0.094 | 0.151 | 1652 | 0 |
| `sma_trend_fast_slow` | 11.3% | 11.3% | -15.9% | 0.112 | 0.187 | 1642 | 0 |
| `sma_trend_confirm` | 10.9% | 10.1% | -15.4% | 0.086 | 0.143 | 1088 | 0 |
| `donchian_trend_vol_filter` | 3.2% | 3.0% | -2.7% | 0.096 | 0.315 | 301 | 0 |
| `donchian_trend` | 4.4% | 2.8% | -4.0% | 0.302 | 0.429 | 377 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 148 | 148 | 37.6% | 23.2% | 0.181 | 9.1 |
| `sma_trend_period200` | 148 | 148 | 37.5% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 148 | 148 | 36.7% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 148 | 148 | 35.4% | 25.7% | 0.101 | 9.1 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 148 | 148 | 35.1% | 25.5% | 0.377 | 8.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 148 | 148 | 34.0% | 25.0% | 0.087 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 148 | 148 | 33.1% | 24.5% | 0.388 | 9.4 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 145 | 145 | 33.0% | 26.2% | 0.137 | 9.0 |
| `sma_trend_period225` | 148 | 148 | 31.4% | 23.1% | 0.126 | 9.0 |
| `sma_trend_period100` | 148 | 148 | 31.3% | 17.9% | 0.059 | 8.8 |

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

- KEEP: `sma_trend_period50` was positive in 148/148 runs (mean holdout 37.6%, worst 23.2%, mean DSR 0.181)
- KEEP: `sma_trend_period200` was positive in 148/148 runs (mean holdout 37.5%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 148/148 runs (mean holdout 36.7%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 148/148 runs (mean holdout 35.4%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 148/148 runs (mean holdout 35.1%, worst 25.5%, mean DSR 0.377)
- FAMILY `sma_trend` has the best median holdout CAGR (27.6%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (19.7%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (19.6%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (15.1%) - add more parameters to it

