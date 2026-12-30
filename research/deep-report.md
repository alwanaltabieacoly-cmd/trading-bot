# Deep research report

- Runs analysed: **233**
- Candidates per run: ~124
- Cumulative candidates evaluated: **28,820**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-30 16:12:24+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2704** (min 0.1681, max 0.4476, over 233 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 37.0% | 33.8% | -14.8% | 0.136 | 0.202 | 2554 | 0 |
| `sma_trend_vol_filter` | 27.1% | 24.1% | -8.9% | 0.105 | 0.503 | 7179 | 0 |
| `sma_trend_efficiency` | 25.5% | 23.7% | -12.7% | 0.217 | 0.411 | 3591 | 0 |
| `ema_trend` | 22.3% | 19.8% | -13.8% | 0.105 | 0.155 | 1389 | 0 |
| `sma_trend_confirm` | 18.1% | 17.0% | -14.5% | 0.085 | 0.143 | 1768 | 0 |
| `ema_trend_regime` | 17.6% | 15.7% | -9.7% | 0.048 | 0.130 | 1633 | 0 |
| `sma_trend_slope` | 16.8% | 15.4% | -12.6% | 0.094 | 0.151 | 2672 | 0 |
| `sma_trend_fast_slow` | 16.5% | 13.9% | -15.4% | 0.110 | 0.187 | 2662 | 0 |
| `donchian_trend` | 5.9% | 4.9% | -3.8% | 0.300 | 0.429 | 632 | 0 |
| `donchian_trend_vol_filter` | 4.4% | 3.9% | -2.4% | 0.092 | 0.315 | 471 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 233 | 233 | 50.2% | 23.2% | 0.176 | 9.4 |
| `sma_trend_period100` | 233 | 233 | 47.9% | 17.9% | 0.056 | 9.3 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 233 | 233 | 47.5% | 18.0% | 0.350 | 9.7 |
| `sma_trend_period200` | 233 | 233 | 46.8% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 233 | 233 | 45.7% | 27.4% | 0.345 | 8.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 233 | 233 | 45.5% | 24.5% | 0.369 | 9.3 |
| `sma_trend_period175` | 233 | 233 | 44.7% | 25.7% | 0.100 | 9.4 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 233 | 233 | 44.4% | 25.5% | 0.374 | 8.5 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 233 | 233 | 42.6% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 230 | 230 | 40.2% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 233/233 runs (mean holdout 50.2%, worst 23.2%, mean DSR 0.176)
- KEEP: `sma_trend_period100` was positive in 233/233 runs (mean holdout 47.9%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` was positive in 233/233 runs (mean holdout 47.5%, worst 18.0%, mean DSR 0.350)
- KEEP: `sma_trend_period200` was positive in 233/233 runs (mean holdout 46.8%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 233/233 runs (mean holdout 45.7%, worst 27.4%, mean DSR 0.345)
- FAMILY `sma_trend` has the best median holdout CAGR (33.8%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (24.1%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (23.7%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (19.8%) - add more parameters to it

