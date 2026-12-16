# Deep research report

- Runs analysed: **179**
- Candidates per run: ~124
- Cumulative candidates evaluated: **22,124**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-16 18:01:29+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2526** (min 0.1681, max 0.4476, over 179 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 30.3% | 29.9% | -15.2% | 0.137 | 0.202 | 1960 | 0 |
| `sma_trend_efficiency` | 21.1% | 21.4% | -13.0% | 0.218 | 0.411 | 2727 | 0 |
| `sma_trend_vol_filter` | 22.7% | 21.3% | -9.3% | 0.107 | 0.503 | 5613 | 0 |
| `ema_trend` | 17.6% | 16.6% | -14.2% | 0.105 | 0.155 | 1065 | 0 |
| `ema_trend_regime` | 14.1% | 13.1% | -10.1% | 0.049 | 0.130 | 1255 | 0 |
| `sma_trend_slope` | 13.0% | 12.7% | -13.0% | 0.094 | 0.151 | 2024 | 0 |
| `sma_trend_confirm` | 13.4% | 12.2% | -15.0% | 0.085 | 0.143 | 1336 | 0 |
| `sma_trend_fast_slow` | 13.0% | 12.1% | -15.7% | 0.111 | 0.187 | 2014 | 0 |
| `donchian_trend` | 5.0% | 4.2% | -3.9% | 0.301 | 0.429 | 470 | 0 |
| `donchian_trend_vol_filter` | 3.7% | 3.4% | -2.6% | 0.094 | 0.315 | 363 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 179 | 179 | 41.8% | 23.2% | 0.179 | 9.2 |
| `sma_trend_period200` | 179 | 179 | 40.6% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 179 | 179 | 39.7% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 179 | 179 | 38.5% | 25.7% | 0.101 | 9.3 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 179 | 179 | 38.2% | 25.5% | 0.376 | 8.4 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 179 | 179 | 36.9% | 25.0% | 0.087 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 179 | 179 | 36.1% | 24.5% | 0.379 | 9.3 |
| `sma_trend_period100` | 179 | 179 | 36.1% | 17.9% | 0.057 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 179 | 179 | 35.7% | 18.0% | 0.372 | 9.6 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 176 | 176 | 35.5% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 179/179 runs (mean holdout 41.8%, worst 23.2%, mean DSR 0.179)
- KEEP: `sma_trend_period200` was positive in 179/179 runs (mean holdout 40.6%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 179/179 runs (mean holdout 39.7%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 179/179 runs (mean holdout 38.5%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 179/179 runs (mean holdout 38.2%, worst 25.5%, mean DSR 0.376)
- FAMILY `sma_trend` has the best median holdout CAGR (29.9%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (21.4%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (21.3%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (16.6%) - add more parameters to it

