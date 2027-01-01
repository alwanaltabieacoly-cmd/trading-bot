# Deep research report

- Runs analysed: **240**
- Candidates per run: ~124
- Cumulative candidates evaluated: **29,688**
- Window: 2026-10-20 00:41:09+00:00 -> 2027-01-01 17:30:57+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2726** (min 0.1681, max 0.4476, over 240 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 37.6% | 34.3% | -14.7% | 0.136 | 0.202 | 2631 | 0 |
| `sma_trend_vol_filter` | 27.5% | 24.4% | -8.9% | 0.105 | 0.503 | 7382 | 0 |
| `sma_trend_efficiency` | 26.0% | 24.1% | -12.7% | 0.217 | 0.411 | 3703 | 0 |
| `ema_trend` | 22.8% | 20.4% | -13.8% | 0.105 | 0.155 | 1431 | 0 |
| `sma_trend_confirm` | 18.5% | 17.3% | -14.5% | 0.085 | 0.143 | 1824 | 0 |
| `ema_trend_regime` | 18.0% | 15.9% | -9.6% | 0.048 | 0.130 | 1682 | 0 |
| `sma_trend_slope` | 17.1% | 15.8% | -12.6% | 0.094 | 0.151 | 2756 | 0 |
| `sma_trend_fast_slow` | 16.8% | 14.0% | -15.3% | 0.110 | 0.187 | 2746 | 0 |
| `donchian_trend` | 6.1% | 5.0% | -3.8% | 0.300 | 0.429 | 653 | 0 |
| `donchian_trend_vol_filter` | 4.5% | 4.0% | -2.4% | 0.092 | 0.315 | 485 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 240 | 240 | 50.8% | 23.2% | 0.176 | 9.4 |
| `sma_trend_period100` | 240 | 240 | 49.1% | 17.9% | 0.055 | 9.3 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 240 | 240 | 48.6% | 18.0% | 0.348 | 9.7 |
| `sma_trend_period200` | 240 | 240 | 47.3% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 240 | 240 | 46.4% | 24.5% | 0.369 | 9.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 240 | 240 | 46.3% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 240 | 240 | 45.2% | 25.7% | 0.100 | 9.5 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 240 | 240 | 44.9% | 25.5% | 0.373 | 8.6 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 240 | 240 | 43.1% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 237 | 237 | 40.6% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 240/240 runs (mean holdout 50.8%, worst 23.2%, mean DSR 0.176)
- KEEP: `sma_trend_period100` was positive in 240/240 runs (mean holdout 49.1%, worst 17.9%, mean DSR 0.055)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` was positive in 240/240 runs (mean holdout 48.6%, worst 18.0%, mean DSR 0.348)
- KEEP: `sma_trend_period200` was positive in 240/240 runs (mean holdout 47.3%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` was positive in 240/240 runs (mean holdout 46.4%, worst 24.5%, mean DSR 0.369)
- FAMILY `sma_trend` has the best median holdout CAGR (34.3%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (24.4%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (24.1%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (20.4%) - add more parameters to it

