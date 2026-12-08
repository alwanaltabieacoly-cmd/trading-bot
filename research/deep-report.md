# Deep research report

- Runs analysed: **165**
- Candidates per run: ~124
- Cumulative candidates evaluated: **20,388**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-08 02:06:46+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2446** (min 0.1681, max 0.4476, over 165 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 28.7% | 28.8% | -15.4% | 0.138 | 0.202 | 1806 | 0 |
| `sma_trend_efficiency` | 20.1% | 20.8% | -13.1% | 0.218 | 0.411 | 2503 | 0 |
| `sma_trend_vol_filter` | 21.7% | 20.7% | -9.4% | 0.107 | 0.503 | 5195 | 0 |
| `ema_trend` | 16.4% | 15.9% | -14.4% | 0.105 | 0.155 | 981 | 0 |
| `ema_trend_regime` | 13.2% | 12.5% | -10.2% | 0.049 | 0.130 | 1157 | 0 |
| `sma_trend_slope` | 12.1% | 11.9% | -13.1% | 0.094 | 0.151 | 1856 | 0 |
| `sma_trend_fast_slow` | 12.2% | 11.7% | -15.8% | 0.112 | 0.187 | 1846 | 0 |
| `sma_trend_confirm` | 12.2% | 11.3% | -15.2% | 0.085 | 0.143 | 1224 | 0 |
| `donchian_trend_vol_filter` | 3.5% | 3.2% | -2.6% | 0.095 | 0.315 | 335 | 0 |
| `donchian_trend` | 4.8% | 3.2% | -4.0% | 0.301 | 0.429 | 428 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 165 | 165 | 40.0% | 23.2% | 0.180 | 9.2 |
| `sma_trend_period200` | 165 | 165 | 39.2% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 165 | 165 | 38.3% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 165 | 165 | 37.0% | 25.7% | 0.101 | 9.2 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 165 | 165 | 36.7% | 25.5% | 0.376 | 8.4 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 165 | 165 | 35.6% | 25.0% | 0.087 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 165 | 165 | 34.6% | 24.5% | 0.383 | 9.4 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 162 | 162 | 34.3% | 26.2% | 0.137 | 9.0 |
| `sma_trend_period100` | 165 | 165 | 33.8% | 17.9% | 0.058 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 165 | 165 | 33.6% | 18.0% | 0.380 | 9.5 |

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

- KEEP: `sma_trend_period50` was positive in 165/165 runs (mean holdout 40.0%, worst 23.2%, mean DSR 0.180)
- KEEP: `sma_trend_period200` was positive in 165/165 runs (mean holdout 39.2%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 165/165 runs (mean holdout 38.3%, worst 27.4%, mean DSR 0.345)
- KEEP: `sma_trend_period175` was positive in 165/165 runs (mean holdout 37.0%, worst 25.7%, mean DSR 0.101)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 165/165 runs (mean holdout 36.7%, worst 25.5%, mean DSR 0.376)
- FAMILY `sma_trend` has the best median holdout CAGR (28.8%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (20.8%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (20.7%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (15.9%) - add more parameters to it

