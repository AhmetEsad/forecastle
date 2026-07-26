# G7 Expanding Recursive Benchmark

This directory contains the final curated evidence for expanding walk-forward evaluation with
recursive 20-step log-return forecasting across the seven G7 markets.

## Study Design

- Calendar bounds: 2006-01-04 through 2026-07-22
- Markets: Canada, France, Germany, Italy, Japan, the United Kingdom, and the United States
- Models: naive persistence, linear regression, CNN1D, LSTM-GRU, DNFS, and MLP
- Features: Close only; Close with SMA, RSI, and MACD
- Neural seeds: `1`, `7`, `42`, `123`, and `2026`
- Deterministic baseline seed: `42`
- Planned and completed physical runs: 308
- Failed or divergent runs: 0

Each market retains its native trading sessions. Both feature conditions use the same 33-row
warm-up, usable dates, fold boundaries, forecast origins, target dates, and horizons. The DAX
source is Yahoo's `^GDAXI` performance index and therefore incorporates distributions.

## Integrity

All source slices passed their canonical-plan checks. Persistence predictions and metrics are
identical between feature conditions. Deterministic controls are stored once and broadcast only
when calculating seed-relative comparisons; no duplicate baseline runs are counted.

## Aggregate Price-RMSE Results

| Market | Best configuration | Difference from persistence | Seeds beating persistence |
| --- | --- | ---: | ---: |
| Canada | indicator CNN1D | 6.58% better | 5/5 |
| France | indicator DNFS | 0.38% better | 2/5 |
| Germany | Close-only LSTM-GRU | 0.54% better | 4/5 |
| Italy | naive persistence | 0.00% | n/a |
| Japan | Close-only MLP | 0.97% better | 3/5 |
| United Kingdom | naive persistence | 0.00% | n/a |
| United States | Close-only MLP | 4.59% better | 5/5 |

Canada and the United States provide the strongest learned-model evidence. France, Germany, and
Japan are close enough to persistence that their small aggregate gains should be treated
cautiously. Italy and the United Kingdom remain persistence markets under this protocol.

At the matched `t+20` endpoint, indicator CNN1D is best in Canada, Japan, and the United States;
indicator DNFS is best in Germany. The endpoint comparison is summarized with all four
methodologies in `../g7_full_factorial_h20/`.

## Feature and Stability Findings

Indicators improve DNFS in all seven markets and CNN1D in six. They usually worsen MLP, linear
regression, and LSTM-GRU. Indicator CNN1D beats persistence in all five Canadian seeds. Several
United States configurations also beat persistence in all five seeds, including Close-only
LSTM-GRU and MLP.

Return MAPE is retained only as a diagnostic and is not used for ranking. Return R-squared is often
negative, while price R-squared is inflated by trending index levels. Price RMSE, price MAE, and
matched improvement over persistence remain the primary comparisons.

## Curated Artifacts

- `manifest.csv`, `completion_summary.*`, and `divergence_frequency.*`: complete run accounting.
- `aggregate_metrics.*`, `model_rankings.*`, and `run_results.csv`: model and seed comparisons.
- `indicator_effects.csv` and `indicator_effect_summary.*`: paired feature effects.
- `aggregate_horizon_metrics.csv` and `aggregate_fold_metrics.csv`: horizon and fold stability.
- `seed_stability.csv`: seed variation by market, feature condition, and model.
- `integrity/source_integrity.csv`: canonical-plan checks for every source slice.
- `matched_origins/`: exact dated forecast schedules for all seven markets.
- `metadata/` and `study_metadata_*.yaml`: configuration and package provenance.
- `plots/`: ranking, feature, market, horizon, and seed-stability figures.

Checkpoints, queue logs, timestamped run directories, and raw per-run predictions are intentionally
omitted. The committed configurations and fixed dataset snapshots reproduce those artifacts.
