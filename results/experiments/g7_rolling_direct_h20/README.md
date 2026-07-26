# G7 Rolling Direct Horizon-20 Benchmark

This directory contains the curated five-seed benchmark using rolling walk-forward evaluation and
direct endpoint forecasting at `t+20`.

## Study Design and Integrity

- Markets: seven G7 benchmark indices
- Models: persistence, linear regression, CNN1D, LSTM-GRU, DNFS, and MLP
- Features: Close only; Close with SMA, RSI, and MACD
- Neural seeds: `1`, `7`, `42`, `123`, and `2026`
- Completed physical runs: 308 of 308
- Failed or divergent runs: 0

All canonical-plan checks passed. The report contains only `horizon_step=20`.

## Aggregate Price-RMSE Results

| Market | Best configuration | Difference from persistence | Seeds beating persistence |
| --- | --- | ---: | ---: |
| Canada | naive persistence | 0.00% | n/a |
| France | naive persistence | 0.00% | n/a |
| Germany | naive persistence | 0.00% | n/a |
| Italy | naive persistence | 0.00% | n/a |
| Japan | Close-only MLP | 1.76% better | 4/5 |
| United Kingdom | naive persistence | 0.00% | n/a |
| United States | indicator DNFS | 3.97% better | 5/5 |

Rolling-direct forecasting is the weakest broad methodology. Recursive step 20 beats direct
`t+20` in 65 of 70 matched learned-model conditions, with a mean direct penalty of 10.71%.
Expanding-direct beats rolling-direct in 55 of 70 conditions, with a mean rolling penalty of
9.29%.

Indicators help DNFS in six markets and CNN1D in five. They usually worsen MLP, LSTM-GRU, and
linear regression.

## Curated Artifacts

The directory contains manifests, aggregate and per-run metrics, fold and endpoint summaries,
feature effects, seed stability, exact schedules, source integrity, metadata, and key plots.
Checkpoints, raw predictions, queue state, and timestamped run directories are omitted.
