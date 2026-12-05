# Deep research report

- Runs analysed: **157**
- Candidates per run: ~124
- Cumulative candidates evaluated: **19,396**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-05 01:52:58+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2394** (min 0.1681, max 0.4476, over 157 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 27.9% | 28.1% | -15.5% | 0.138 | 0.202 | 1718 | 0 |
| `sma_trend_vol_filter` | 21.2% | 20.4% | -9.5% | 0.108 | 0.503 | 4955 | 0 |
| `sma_trend_efficiency` | 19.6% | 20.3% | -13.1% | 0.219 | 0.411 | 2375 | 0 |
| `ema_trend` | 15.7% | 15.6% | -14.5% | 0.105 | 0.155 | 933 | 0 |
| `ema_trend_regime` | 12.7% | 12.1% | -10.3% | 0.049 | 0.130 | 1101 | 0 |
| `sma_trend_slope` | 11.5% | 11.7% | -13.2% | 0.094 | 0.151 | 1760 | 0 |
| `sma_trend_fast_slow` | 11.8% | 11.5% | -15.8% | 0.112 | 0.187 | 1750 | 0 |
| `sma_trend_confirm` | 11.6% | 11.0% | -15.3% | 0.086 | 0.143 | 1160 | 0 |
| `donchian_trend` | 4.6% | 3.2% | -4.0% | 0.302 | 0.429 | 404 | 0 |
| `donchian_trend_vol_filter` | 3.4% | 3.1% | -2.6% | 0.095 | 0.315 | 319 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 157 | 157 | 38.9% | 23.2% | 0.180 | 9.2 |
| `sma_trend_period200` | 157 | 157 | 38.4% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 157 | 157 | 37.5% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 157 | 157 | 36.2% | 25.7% | 0.101 | 9.2 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 157 | 157 | 36.0% | 25.5% | 0.377 | 8.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 157 | 157 | 34.8% | 25.0% | 0.087 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 157 | 157 | 33.9% | 24.5% | 0.385 | 9.4 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 154 | 154 | 33.7% | 26.2% | 0.137 | 9.0 |
| `sma_trend_period100` | 157 | 157 | 32.6% | 17.9% | 0.059 | 8.9 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 157 | 157 | 32.4% | 18.0% | 0.385 | 9.5 |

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

- KEEP: `sma_trend_period50` was positive in 157/157 runs (mean holdout 38.9%, worst 23.2%, mean DSR 0.180)
- KEEP: `sma_trend_period200` was positive in 157/157 runs (mean holdout 38.4%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 157/157 runs (mean holdout 37.5%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 157/157 runs (mean holdout 36.2%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 157/157 runs (mean holdout 36.0%, worst 25.5%, mean DSR 0.377)
- FAMILY `sma_trend` has the best median holdout CAGR (28.1%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (20.4%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (20.3%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (15.6%) - add more parameters to it

