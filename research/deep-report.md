# Deep research report

- Runs analysed: **184**
- Candidates per run: ~124
- Cumulative candidates evaluated: **22,744**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-17 22:52:16+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2545** (min 0.1681, max 0.4476, over 184 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 30.9% | 30.1% | -15.2% | 0.137 | 0.202 | 2015 | 0 |
| `sma_trend_efficiency` | 21.5% | 21.6% | -13.0% | 0.218 | 0.411 | 2807 | 0 |
| `sma_trend_vol_filter` | 23.1% | 21.6% | -9.2% | 0.106 | 0.503 | 5758 | 0 |
| `ema_trend` | 18.1% | 16.8% | -14.2% | 0.105 | 0.155 | 1095 | 0 |
| `ema_trend_regime` | 14.5% | 13.1% | -10.0% | 0.049 | 0.130 | 1290 | 0 |
| `sma_trend_slope` | 13.3% | 13.0% | -12.9% | 0.094 | 0.151 | 2084 | 0 |
| `sma_trend_confirm` | 13.8% | 12.6% | -15.0% | 0.085 | 0.143 | 1376 | 0 |
| `sma_trend_fast_slow` | 13.3% | 12.2% | -15.6% | 0.111 | 0.187 | 2074 | 0 |
| `donchian_trend` | 5.1% | 4.4% | -3.9% | 0.301 | 0.429 | 485 | 0 |
| `donchian_trend_vol_filter` | 3.8% | 3.4% | -2.6% | 0.094 | 0.315 | 373 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 184 | 184 | 42.6% | 23.2% | 0.178 | 9.3 |
| `sma_trend_period200` | 184 | 184 | 41.2% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 184 | 184 | 40.3% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 184 | 184 | 39.0% | 25.7% | 0.101 | 9.3 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 184 | 184 | 38.8% | 25.5% | 0.375 | 8.4 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 184 | 184 | 37.5% | 25.0% | 0.087 | 9.0 |
| `sma_trend_period100` | 184 | 184 | 37.2% | 17.9% | 0.057 | 9.1 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 184 | 184 | 36.9% | 24.5% | 0.378 | 9.3 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 184 | 184 | 36.8% | 18.0% | 0.369 | 9.6 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 181 | 181 | 36.0% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 184/184 runs (mean holdout 42.6%, worst 23.2%, mean DSR 0.178)
- KEEP: `sma_trend_period200` was positive in 184/184 runs (mean holdout 41.2%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 184/184 runs (mean holdout 40.3%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 184/184 runs (mean holdout 39.0%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 184/184 runs (mean holdout 38.8%, worst 25.5%, mean DSR 0.375)
- FAMILY `sma_trend` has the best median holdout CAGR (30.1%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (21.6%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (21.6%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (16.8%) - add more parameters to it

