# Deep research report

- Runs analysed: **150**
- Candidates per run: ~124
- Cumulative candidates evaluated: **18,528**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-11-30 11:42:36+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2345** (min 0.1681, max 0.4476, over 150 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 27.1% | 27.6% | -15.6% | 0.138 | 0.202 | 1641 | 0 |
| `sma_trend_efficiency` | 19.1% | 19.8% | -13.2% | 0.219 | 0.411 | 2263 | 0 |
| `sma_trend_vol_filter` | 20.8% | 19.8% | -9.5% | 0.108 | 0.503 | 4745 | 0 |
| `ema_trend` | 15.1% | 15.1% | -14.6% | 0.105 | 0.155 | 891 | 0 |
| `ema_trend_regime` | 12.3% | 11.8% | -10.4% | 0.049 | 0.130 | 1052 | 0 |
| `sma_trend_slope` | 11.1% | 11.3% | -13.3% | 0.094 | 0.151 | 1676 | 0 |
| `sma_trend_fast_slow` | 11.4% | 11.3% | -15.9% | 0.112 | 0.187 | 1666 | 0 |
| `sma_trend_confirm` | 11.0% | 10.2% | -15.4% | 0.086 | 0.143 | 1104 | 0 |
| `donchian_trend_vol_filter` | 3.3% | 3.1% | -2.7% | 0.096 | 0.315 | 305 | 0 |
| `donchian_trend` | 4.5% | 2.9% | -4.0% | 0.302 | 0.429 | 383 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 150 | 150 | 37.9% | 23.2% | 0.181 | 9.1 |
| `sma_trend_period200` | 150 | 150 | 37.7% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 150 | 150 | 36.9% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 150 | 150 | 35.5% | 25.7% | 0.101 | 9.1 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 150 | 150 | 35.3% | 25.5% | 0.377 | 8.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 150 | 150 | 34.2% | 25.0% | 0.087 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 150 | 150 | 33.3% | 24.5% | 0.387 | 9.4 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 147 | 147 | 33.1% | 26.2% | 0.137 | 9.0 |
| `sma_trend_period100` | 150 | 150 | 31.6% | 17.9% | 0.059 | 8.9 |
| `sma_trend_period225` | 150 | 150 | 31.5% | 23.1% | 0.126 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 150/150 runs (mean holdout 37.9%, worst 23.2%, mean DSR 0.181)
- KEEP: `sma_trend_period200` was positive in 150/150 runs (mean holdout 37.7%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 150/150 runs (mean holdout 36.9%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 150/150 runs (mean holdout 35.5%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 150/150 runs (mean holdout 35.3%, worst 25.5%, mean DSR 0.377)
- FAMILY `sma_trend` has the best median holdout CAGR (27.6%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (19.8%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (19.8%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (15.1%) - add more parameters to it

