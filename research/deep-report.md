# Deep research report

- Runs analysed: **202**
- Candidates per run: ~124
- Cumulative candidates evaluated: **24,976**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-22 09:00:18+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2609** (min 0.1681, max 0.4476, over 202 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 33.1% | 31.1% | -15.0% | 0.137 | 0.202 | 2213 | 0 |
| `sma_trend_vol_filter` | 24.6% | 22.7% | -9.1% | 0.106 | 0.503 | 6280 | 0 |
| `sma_trend_efficiency` | 23.0% | 22.3% | -12.9% | 0.218 | 0.411 | 3095 | 0 |
| `ema_trend` | 19.7% | 17.5% | -14.0% | 0.105 | 0.155 | 1203 | 0 |
| `sma_trend_confirm` | 15.4% | 14.9% | -14.8% | 0.085 | 0.143 | 1520 | 0 |
| `sma_trend_slope` | 14.6% | 14.1% | -12.8% | 0.094 | 0.151 | 2300 | 0 |
| `ema_trend_regime` | 15.7% | 13.9% | -9.9% | 0.049 | 0.130 | 1416 | 0 |
| `sma_trend_fast_slow` | 14.5% | 13.0% | -15.5% | 0.111 | 0.187 | 2290 | 0 |
| `donchian_trend` | 5.4% | 4.6% | -3.9% | 0.300 | 0.429 | 539 | 0 |
| `donchian_trend_vol_filter` | 4.0% | 3.6% | -2.5% | 0.093 | 0.315 | 409 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 202 | 202 | 45.4% | 23.2% | 0.177 | 9.3 |
| `sma_trend_period200` | 202 | 202 | 43.2% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 202 | 202 | 42.2% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 202 | 202 | 41.2% | 25.7% | 0.101 | 9.4 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 202 | 202 | 40.9% | 25.5% | 0.375 | 8.5 |
| `sma_trend_period100` | 202 | 202 | 40.8% | 17.9% | 0.057 | 9.1 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 202 | 202 | 40.5% | 18.0% | 0.361 | 9.6 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 202 | 202 | 39.8% | 24.5% | 0.374 | 9.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 202 | 202 | 39.3% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 199 | 199 | 37.6% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 202/202 runs (mean holdout 45.4%, worst 23.2%, mean DSR 0.177)
- KEEP: `sma_trend_period200` was positive in 202/202 runs (mean holdout 43.2%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 202/202 runs (mean holdout 42.2%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 202/202 runs (mean holdout 41.2%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 202/202 runs (mean holdout 40.9%, worst 25.5%, mean DSR 0.375)
- FAMILY `sma_trend` has the best median holdout CAGR (31.1%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (22.7%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (22.3%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (17.5%) - add more parameters to it

