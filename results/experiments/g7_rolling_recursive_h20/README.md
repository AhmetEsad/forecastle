# G7 Rolling Recursive Benchmark

This directory contains the curated five-seed benchmark using rolling walk-forward evaluation and
recursive 20-step log-return forecasting.

## Study Design and Integrity

- Markets: seven G7 benchmark indices
- Models: persistence, linear regression, CNN1D, LSTM-GRU, DNFS, and MLP
- Features: Close only; Close with SMA, RSI, and MACD
- Neural seeds: `1`, `7`, `42`, `123`, and `2026`
- Completed physical runs: 308 of 308
- Failed or divergent runs: 0

All source integrity checks passed. Forecast schedules are identical to the expanding-recursive
study; only the training-window policy changes.

## Aggregate Price-RMSE Results

| Market | Best configuration | Difference from persistence | Seeds beating persistence |
| --- | --- | ---: | ---: |
| Canada | indicator DNFS | 4.66% better | 5/5 |
| France | indicator DNFS | 2.39% better | 4/5 |
| Germany | indicator DNFS | 0.14% better | 2/5 |
| Italy | naive persistence | 0.00% | n/a |
| Japan | naive persistence | 0.00% | n/a |
| United Kingdom | naive persistence | 0.00% | n/a |
| United States | indicator DNFS | 5.21% better | 5/5 |

DNFS is the clearest beneficiary of rolling history. It improves relative to its expanding result
in 10 of 14 feature-market conditions, but rolling does not become the stronger general window
policy.

At recursive step 20, expanding has lower RMSE in 48 of 70 matched learned-model conditions.
Rolling wins 22 and has a mean 5.17% penalty. The rolling disadvantage grows toward later recursive
horizons, consistent with longer historical context stabilizing compounded forecasts.

Indicators help DNFS in five markets and CNN1D in four. Their effect on LSTM-GRU is mixed, while
they worsen MLP and linear regression on average.

## Curated Artifacts

The directory contains manifests, aggregate and per-run metrics, fold and horizon summaries,
feature effects, seed stability, exact schedules, source integrity, metadata, and key plots.
Checkpoints, raw predictions, queue state, and timestamped run directories are omitted.
