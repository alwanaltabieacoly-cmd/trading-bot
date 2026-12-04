# Deep research report

- Runs analysed: **155**
- Candidates per run: ~124
- Cumulative candidates evaluated: **19,148**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-04 09:46:08+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2381** (min 0.1681, max 0.4476, over 155 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 27.7% | 28.1% | -15.5% | 0.138 | 0.202 | 1696 | 0 |
| `sma_trend_vol_filter` | 21.1% | 20.3% | -9.5% | 0.108 | 0.503 | 4895 | 0 |
| `sma_trend_efficiency` | 19.4% | 20.1% | -13.1% | 0.219 | 0.411 | 2343 | 0 |
| `ema_trend` | 15.5% | 15.5% | -14.5% | 0.105 | 0.155 | 921 | 0 |
| `ema_trend_regime` | 12.6% | 12.0% | -10.3% | 0.049 | 0.130 | 1087 | 0 |
| `sma_trend_slope` | 11.4% | 11.6% | -13.2% | 0.094 | 0.151 | 1736 | 0 |
| `sma_trend_fast_slow` | 11.7% | 11.5% | -15.8% | 0.112 | 0.187 | 1726 | 0 |
| `sma_trend_confirm` | 11.5% | 10.6% | -15.3% | 0.086 | 0.143 | 1144 | 0 |
| `donchian_trend_vol_filter` | 3.4% | 3.1% | -2.6% | 0.096 | 0.315 | 315 | 0 |
| `donchian_trend` | 4.6% | 2.9% | -4.0% | 0.302 | 0.429 | 398 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 155 | 155 | 38.6% | 23.2% | 0.180 | 9.2 |
| `sma_trend_period200` | 155 | 155 | 38.2% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 155 | 155 | 37.3% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 155 | 155 | 36.0% | 25.7% | 0.101 | 9.2 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 155 | 155 | 35.8% | 25.5% | 0.377 | 8.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 155 | 155 | 34.6% | 25.0% | 0.087 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 155 | 155 | 33.7% | 24.5% | 0.386 | 9.4 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 152 | 152 | 33.5% | 26.2% | 0.137 | 9.0 |
| `sma_trend_period100` | 155 | 155 | 32.3% | 17.9% | 0.059 | 8.9 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 155 | 155 | 32.1% | 18.0% | 0.386 | 9.5 |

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

- KEEP: `sma_trend_period50` was positive in 155/155 runs (mean holdout 38.6%, worst 23.2%, mean DSR 0.180)
- KEEP: `sma_trend_period200` was positive in 155/155 runs (mean holdout 38.2%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 155/155 runs (mean holdout 37.3%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 155/155 runs (mean holdout 36.0%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 155/155 runs (mean holdout 35.8%, worst 25.5%, mean DSR 0.377)
- FAMILY `sma_trend` has the best median holdout CAGR (28.1%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (20.3%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (20.1%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (15.5%) - add more parameters to it

