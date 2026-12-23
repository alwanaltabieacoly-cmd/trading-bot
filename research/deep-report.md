# Deep research report

- Runs analysed: **206**
- Candidates per run: ~124
- Cumulative candidates evaluated: **25,472**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-23 10:11:02+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2621** (min 0.1681, max 0.4476, over 206 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 33.6% | 31.4% | -15.0% | 0.137 | 0.202 | 2257 | 0 |
| `sma_trend_vol_filter` | 24.9% | 22.8% | -9.1% | 0.106 | 0.503 | 6396 | 0 |
| `sma_trend_efficiency` | 23.3% | 22.5% | -12.8% | 0.218 | 0.411 | 3159 | 0 |
| `ema_trend` | 20.1% | 17.7% | -14.0% | 0.105 | 0.155 | 1227 | 0 |
| `sma_trend_confirm` | 15.7% | 15.2% | -14.7% | 0.085 | 0.143 | 1552 | 0 |
| `sma_trend_slope` | 14.8% | 14.3% | -12.8% | 0.094 | 0.151 | 2348 | 0 |
| `ema_trend_regime` | 15.9% | 14.1% | -9.8% | 0.049 | 0.130 | 1444 | 0 |
| `sma_trend_fast_slow` | 14.8% | 13.2% | -15.5% | 0.111 | 0.187 | 2338 | 0 |
| `donchian_trend` | 5.5% | 4.7% | -3.8% | 0.300 | 0.429 | 551 | 0 |
| `donchian_trend_vol_filter` | 4.1% | 3.6% | -2.5% | 0.093 | 0.315 | 417 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 206 | 206 | 46.0% | 23.2% | 0.177 | 9.3 |
| `sma_trend_period200` | 206 | 206 | 43.6% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 206 | 206 | 42.6% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period100` | 206 | 206 | 41.8% | 17.9% | 0.056 | 9.2 |
| `sma_trend_period175` | 206 | 206 | 41.7% | 25.7% | 0.101 | 9.4 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 206 | 206 | 41.4% | 25.5% | 0.374 | 8.5 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 206 | 206 | 41.4% | 18.0% | 0.360 | 9.6 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 206 | 206 | 40.5% | 24.5% | 0.374 | 9.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 206 | 206 | 39.7% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 203 | 203 | 37.9% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 206/206 runs (mean holdout 46.0%, worst 23.2%, mean DSR 0.177)
- KEEP: `sma_trend_period200` was positive in 206/206 runs (mean holdout 43.6%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 206/206 runs (mean holdout 42.6%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period100` was positive in 206/206 runs (mean holdout 41.8%, worst 17.9%, mean DSR 0.056)
- KEEP: `sma_trend_period175` was positive in 206/206 runs (mean holdout 41.7%, worst 25.7%, mean DSR 0.101)
- FAMILY `sma_trend` has the best median holdout CAGR (31.4%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (22.8%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (22.5%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (17.7%) - add more parameters to it

