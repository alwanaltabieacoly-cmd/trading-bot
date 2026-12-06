# Deep research report

- Runs analysed: **161**
- Candidates per run: ~124
- Cumulative candidates evaluated: **19,892**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-06 10:29:11+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2421** (min 0.1681, max 0.4476, over 161 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 28.3% | 28.3% | -15.4% | 0.138 | 0.202 | 1762 | 0 |
| `sma_trend_vol_filter` | 21.5% | 20.6% | -9.4% | 0.107 | 0.503 | 5075 | 0 |
| `sma_trend_efficiency` | 19.8% | 20.6% | -13.1% | 0.219 | 0.411 | 2439 | 0 |
| `ema_trend` | 16.0% | 15.8% | -14.4% | 0.105 | 0.155 | 957 | 0 |
| `ema_trend_regime` | 13.0% | 12.4% | -10.2% | 0.049 | 0.130 | 1129 | 0 |
| `sma_trend_slope` | 11.8% | 11.8% | -13.1% | 0.094 | 0.151 | 1808 | 0 |
| `sma_trend_fast_slow` | 12.0% | 11.6% | -15.8% | 0.112 | 0.187 | 1798 | 0 |
| `sma_trend_confirm` | 11.9% | 11.1% | -15.2% | 0.085 | 0.143 | 1192 | 0 |
| `donchian_trend_vol_filter` | 3.5% | 3.2% | -2.6% | 0.095 | 0.315 | 327 | 0 |
| `donchian_trend` | 4.7% | 3.2% | -4.0% | 0.301 | 0.429 | 416 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 161 | 161 | 39.4% | 23.2% | 0.180 | 9.2 |
| `sma_trend_period200` | 161 | 161 | 38.8% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 161 | 161 | 37.9% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 161 | 161 | 36.6% | 25.7% | 0.101 | 9.2 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 161 | 161 | 36.3% | 25.5% | 0.376 | 8.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 161 | 161 | 35.2% | 25.0% | 0.087 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 161 | 161 | 34.3% | 24.5% | 0.384 | 9.4 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 158 | 158 | 34.0% | 26.2% | 0.137 | 9.0 |
| `sma_trend_period100` | 161 | 161 | 33.2% | 17.9% | 0.058 | 8.9 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 161 | 161 | 33.0% | 18.0% | 0.382 | 9.5 |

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

- KEEP: `sma_trend_period50` was positive in 161/161 runs (mean holdout 39.4%, worst 23.2%, mean DSR 0.180)
- KEEP: `sma_trend_period200` was positive in 161/161 runs (mean holdout 38.8%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 161/161 runs (mean holdout 37.9%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 161/161 runs (mean holdout 36.6%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 161/161 runs (mean holdout 36.3%, worst 25.5%, mean DSR 0.376)
- FAMILY `sma_trend` has the best median holdout CAGR (28.3%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (20.6%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (20.6%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (15.8%) - add more parameters to it

