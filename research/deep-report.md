# Deep research report

- Runs analysed: **242**
- Candidates per run: ~124
- Cumulative candidates evaluated: **29,936**
- Window: 2026-10-20 00:41:09+00:00 -> 2027-01-02 06:28:30+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.2734** (min 0.1681, max 0.4476, over 242 runs)
- Verdict: **search is weakly informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 37.8% | 34.4% | -14.7% | 0.136 | 0.202 | 2653 | 0 |
| `sma_trend_vol_filter` | 27.6% | 24.5% | -8.9% | 0.105 | 0.503 | 7440 | 0 |
| `sma_trend_efficiency` | 26.1% | 24.2% | -12.7% | 0.217 | 0.411 | 3735 | 0 |
| `ema_trend` | 23.0% | 20.4% | -13.8% | 0.105 | 0.155 | 1443 | 0 |
| `sma_trend_confirm` | 18.7% | 17.6% | -14.5% | 0.085 | 0.143 | 1840 | 0 |
| `ema_trend_regime` | 18.1% | 16.1% | -9.6% | 0.048 | 0.130 | 1696 | 0 |
| `sma_trend_slope` | 17.3% | 15.9% | -12.6% | 0.094 | 0.151 | 2780 | 0 |
| `sma_trend_fast_slow` | 16.9% | 14.0% | -15.3% | 0.110 | 0.187 | 2770 | 0 |
| `donchian_trend` | 6.1% | 5.0% | -3.8% | 0.300 | 0.429 | 659 | 0 |
| `donchian_trend_vol_filter` | 4.6% | 4.0% | -2.4% | 0.092 | 0.315 | 489 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_period50` | 242 | 242 | 51.0% | 23.2% | 0.176 | 9.4 |
| `sma_trend_period100` | 242 | 242 | 49.4% | 17.9% | 0.055 | 9.3 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 242 | 242 | 48.9% | 18.0% | 0.348 | 9.7 |
| `sma_trend_period200` | 242 | 242 | 47.5% | 28.1% | 0.129 | 9.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 242 | 242 | 46.6% | 24.5% | 0.368 | 9.3 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 242 | 242 | 46.4% | 27.4% | 0.345 | 8.0 |
| `sma_trend_period175` | 242 | 242 | 45.3% | 25.7% | 0.100 | 9.5 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 242 | 242 | 45.0% | 25.5% | 0.373 | 8.6 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 242 | 242 | 43.3% | 25.0% | 0.087 | 9.0 |
| `sma_trend_efficiency_period200_er_n30_er_min0.2` | 239 | 239 | 40.7% | 26.2% | 0.137 | 9.0 |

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

- KEEP: `sma_trend_period50` was positive in 242/242 runs (mean holdout 51.0%, worst 23.2%, mean DSR 0.176)
- KEEP: `sma_trend_period100` was positive in 242/242 runs (mean holdout 49.4%, worst 17.9%, mean DSR 0.055)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` was positive in 242/242 runs (mean holdout 48.9%, worst 18.0%, mean DSR 0.348)
- KEEP: `sma_trend_period200` was positive in 242/242 runs (mean holdout 47.5%, worst 28.1%, mean DSR 0.129)
- KEEP: `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` was positive in 242/242 runs (mean holdout 46.6%, worst 24.5%, mean DSR 0.368)
- FAMILY `sma_trend` has the best median holdout CAGR (34.4%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (24.5%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (24.2%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (20.4%) - add more parameters to it

