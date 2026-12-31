# Deep research report

- Runs analysed: **236**
- Candidates per run: ~124
- Cumulative candidates evaluated: **29,192**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-31 11:03:28+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2713** (min 0.1681, max 0.4476, over 236 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 37.3% | 34.0% | -14.8% | 0.136 | 0.202 | 2587 | 0 |
| `sma_trend_vol_filter` | 27.3% | 24.2% | -8.9% | 0.105 | 0.503 | 7266 | 0 |
| `sma_trend_efficiency` | 25.7% | 23.9% | -12.7% | 0.217 | 0.411 | 3639 | 0 |
| `ema_trend` | 22.5% | 20.1% | -13.8% | 0.105 | 0.155 | 1407 | 0 |
| `sma_trend_confirm` | 18.3% | 17.2% | -14.5% | 0.085 | 0.143 | 1792 | 0 |
| `ema_trend_regime` | 17.8% | 15.7% | -9.7% | 0.048 | 0.130 | 1654 | 0 |
| `sma_trend_slope` | 16.9% | 15.6% | -12.6% | 0.094 | 0.151 | 2708 | 0 |
| `sma_trend_fast_slow` | 16.7% | 13.9% | -15.4% | 0.110 | 0.187 | 2698 | 0 |
| `donchian_trend` | 6.0% | 4.9% | -3.8% | 0.300 | 0.429 | 641 | 0 |
| `donchian_trend_vol_filter` | 4.5% | 3.9% | -2.4% | 0.092 | 0.315 | 477 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 236 | 236 | 50.5% | 23.2% | 0.176 | 9.4 |
| `sma_trend_period100` | 236 | 236 | 48.4% | 17.9% | 0.056 | 9.3 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 236 | 236 | 48.0% | 18.0% | 0.349 | 9.7 |
| `sma_trend_period200` | 236 | 236 | 47.0% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 236 | 236 | 46.0% | 27.4% | 0.345 | 8.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 236 | 236 | 45.9% | 24.5% | 0.369 | 9.3 |
| `sma_trend_period175` | 236 | 236 | 44.9% | 25.7% | 0.100 | 9.5 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 236 | 236 | 44.6% | 25.5% | 0.374 | 8.6 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 236 | 236 | 42.8% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 233 | 233 | 40.4% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 236/236 runs (mean holdout 50.5%, worst 23.2%, mean DSR 0.176)
- KEEP: `sma_trend_period100` was positive in 236/236 runs (mean holdout 48.4%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` was positive in 236/236 runs (mean holdout 48.0%, worst 18.0%, mean DSR 0.349)
- KEEP: `sma_trend_period200` was positive in 236/236 runs (mean holdout 47.0%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 236/236 runs (mean holdout 46.0%, worst 27.4%, mean DSR 0.345)
- FAMILY `sma_trend` has the best median holdout CAGR (34.0%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (24.2%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (23.9%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (20.1%) - add more parameters to it

