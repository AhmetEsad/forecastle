# G7 Expanding Direct Horizon-20 Benchmark

This directory contains the final curated evidence for expanding walk-forward evaluation with
direct endpoint forecasting at `t+20`.

## Study Design

- Calendar bounds: 2006-01-04 through 2026-07-22
- Markets: all seven G7 markets represented by their benchmark indices
- Models: naive persistence, linear regression, CNN1D, LSTM, LSTM-GRU, DNFS, and MLP
- Features: Close only; Close with SMA, RSI, and MACD
- Common neural seeds: `1`, `7`, `42`, `123`, and `2026`
- Standalone LSTM seeds: `1`, `42`, and `2026`
- Deterministic baseline seed: `42`
- Planned and completed physical runs: 350
- Failed or divergent runs: 0
- Forecast output: one endpoint at `t+20`; steps 1 through 19 are not evaluated

Native trading calendars are retained. Close-only and indicator conditions share the same warm-up,
usable dates, fold boundaries, forecast origins, and endpoints.

## Aggregate Price-RMSE Results

| Market | Best direct configuration | Difference from persistence | Seeds beating persistence |
| --- | --- | ---: | ---: |
| Canada | indicator DNFS | 0.53% better | 3/5 |
| France | naive persistence | 0.00% | n/a |
| Germany | naive persistence | 0.00% | n/a |
| Italy | naive persistence | 0.00% | n/a |
| Japan | Close-only MLP | 0.16% better | 3/5 |
| United Kingdom | naive persistence | 0.00% | n/a |
| United States | indicator DNFS | 3.91% better | 5/5 |

Only the United States result is both material and seed-robust. Canada and Japan are best
interpreted as near-ties with persistence.

## Direct Versus Recursive

Against expanding-recursive forecasts at the same `t+20` endpoint:

- Recursive forecasting has lower price RMSE in 62 of 70 shared learned-model conditions.
- Direct forecasting has lower price RMSE in 8 of 70.
- The mean direct penalty is 6.95%; the median is 6.05%.
- Persistence is identical between strategies.

One-step training followed by recursive feedback is therefore substantially stronger than direct
horizon-20 endpoint training in this study.

## LSTM Versus LSTM-GRU

The three-seed standalone-LSTM slice remains intentionally separate from the five-seed common
matrix. LSTM-GRU has lower price RMSE in 13 of 14 market-feature conditions and 32 of 42 paired
seed comparisons, with a mean advantage of 2.13%. Neither recurrent architecture consistently
beats persistence under direct forecasting.

## Feature Findings

Indicators improve DNFS in six markets and CNN1D in four. They worsen standalone LSTM in all seven
markets and generally worsen LSTM-GRU, MLP, and linear regression. Indicators remain a controlled
condition rather than a universal enhancement.

## Curated Artifacts

The directory contains the durable manifest, aggregate and per-run metrics, fold and endpoint
summaries, seed stability, feature effects, canonical schedules, integrity evidence, source
metadata, and key plots. `lstm_vs_lstm_gru.csv` retains the paired recurrent comparison.

Checkpoints, queue logs, timestamped run directories, and raw per-run predictions are intentionally
omitted.
