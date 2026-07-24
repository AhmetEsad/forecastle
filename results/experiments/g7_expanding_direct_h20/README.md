# G7 Expanding Direct Horizon-20 Benchmark

This directory contains the curated evidence from the controlled seven-market benchmark using
expanding walk-forward evaluation and direct endpoint forecasting at `t+20`.

## Study Design

- Model and report revision: `12398e4c35ca8b02a2a20fb2fdea157458ee27a1`
- Calendar bounds: 2006-01-04 through 2026-07-22
- Markets: Canada, France, Germany, Italy, Japan, the United Kingdom, and the United States
- Models: naive persistence, linear regression, CNN1D, LSTM, LSTM-GRU, DNFS, and MLP
- Features: Close only; Close with SMA, RSI, and MACD
- Neural seeds: `1`, `42`, and `2026`
- Deterministic baseline seed: `42`
- Forecast output: one endpoint at `t+20`; steps 1 through 19 are not evaluated
- Planned and completed runs: 238
- Failed or divergent runs: 0

Each market retains its native trading sessions. Close-only and indicator conditions use the same
33-row warm-up, usable dates, fold boundaries, forecast origins, target dates, and horizon. The
DAX source is Yahoo's `^GDAXI` performance index and therefore incorporates distributions.

## Integrity

All 238 runs passed their canonical-plan checks. Persistence predictions and metrics are identical
between feature conditions in every market. The direct report contains only `horizon_step=20`.
Direct forecasts have 38 complete endpoint folds per market except Japan, which has 37.

The direct-versus-recursive comparison uses recursive `horizon_step=20` only. Persistence price
RMSE agrees between strategies to floating-point precision, confirming that the endpoint samples
are aligned.

## Aggregate Price-RMSE Results

| Market | Best direct model and features | Difference from persistence | Seeds beating persistence |
| --- | --- | ---: | ---: |
| Canada | CNN1D with indicators | 3.21% better | 3/3 |
| France | naive persistence | 0.00% | n/a |
| Germany | naive persistence | 0.00% | n/a |
| Italy | naive persistence | 0.00% | n/a |
| Japan | Close-only MLP | 0.45% better | 2/3 |
| United Kingdom | naive persistence | 0.00% | n/a |
| United States | DNFS with indicators | 3.19% better | 3/3 |

Japan is best interpreted as a tie because its mean advantage is below 0.5% and does not hold in
every seed. Canada indicator CNN1D and United States indicator DNFS are the repeatable direct
learned-model results. Persistence remains decisively strongest in France, Italy, and the United
Kingdom, and remains ahead in Germany.

Price MAE selects the same winner in five markets. Germany's Close-only MLP has a slightly lower
MAE than persistence while retaining worse RMSE, and United States indicator CNN1D has the lowest
MAE while indicator DNFS has the lowest RMSE.

## Direct Versus Recursive

Direct `t+20` forecasting is not generally better than recursive forecasting at step 20:

- Recursive forecasting has lower price RMSE in 50 of 56 shared non-persistence
  market/model/feature comparisons.
- The median direct penalty is 7.48%; the mean penalty is 7.74%.
- The substantive direct exceptions are Italy CNN1D and United Kingdom indicator linear
  regression. The other direct advantages are below 0.4%.
- Persistence is identical between the two strategies.

The evidence therefore does not support recursive error accumulation as the dominant source of
endpoint error in this study. One-step training followed by recursive feedback usually produces
better `t+20` forecasts than training a scalar model directly on the horizon-20 endpoint.

## LSTM Versus LSTM-GRU

LSTM-GRU lowers mean direct price RMSE relative to standalone LSTM in 13 of 14 market-feature
conditions and 32 of 42 paired seed comparisons. Its mean and median advantages are approximately
2.1%. Canada with indicators is the only aggregate exception, favoring LSTM by 0.68%.

The hybrid's largest improvements appear for Germany Close, United States Close, Japan indicators,
and both United Kingdom feature conditions. It requires about 41% more training time per complete
walk-forward run. Neither recurrent architecture beats persistence on aggregate direct price RMSE
in any market-feature condition, so the hybrid improvement is real but not sufficient to make
direct recurrent forecasting competitive.

## Feature Effects

Technical indicators remain architecture-dependent:

- DNFS improves in all seven markets, averaging 5.82% lower price RMSE.
- CNN1D improves in four markets, averaging 3.67% lower price RMSE.
- Indicators worsen standalone LSTM in all seven markets by 2.92% on average.
- Indicators worsen LSTM-GRU in all seven markets by 3.79% on average.
- Indicators also worsen MLP and linear regression in every market.

Indicators should therefore be retained as a controlled condition rather than treated as a
universal enhancement.

## Stability and Metric Interpretation

Canada indicator CNN1D beats persistence in 18 of 38 folds despite winning in all three aggregate
seed results, indicating that its aggregate gain is weighted toward larger-error periods. United
States indicator DNFS wins 22 of 38 folds and has a median fold improvement of 5.77%, making it the
more stable direct challenger. Japan Close-only MLP wins 19 of 37 folds with a median fold
improvement of 0.10%, reinforcing the tie interpretation.

Return MAPE is retained only as a diagnostic and is not used for ranking. Its run-level median is
194% and its maximum exceeds 1,100%. Return R-squared is negative in 237 of 238 runs. Price
R-squared is often high because the index levels trend over time, so price RMSE, price MAE, and
matched improvement over persistence remain the primary comparisons.

## Curated Artifacts

- `manifest.csv`, `completion_summary.*`, and `divergence_frequency.*`: complete run accounting.
- `aggregate_metrics.*`, `model_rankings.*`, and `run_results.csv`: combined model comparisons.
- `indicator_effects.csv` and `indicator_effect_summary.*`: paired feature effects.
- `aggregate_horizon_metrics.csv`: direct endpoint metrics; every row is horizon 20.
- `aggregate_fold_metrics.csv`: fold-level stability across seeds.
- `seed_stability.csv`: seed variation by market, feature condition, and model.
- `direct_vs_recursive_h20.csv`: matched direct endpoint versus recursive step-20 results.
- `lstm_vs_lstm_gru.csv`: aggregate, seed, and fold comparisons for the recurrent architectures.
- `integrity/`: baseline and neural canonical-plan validation.
- `matched_origins/`: exact dated direct forecast schedules for all seven markets.
- `study_metadata_*.yaml`: configuration hashes, package provenance, and run definitions.
- `plots/`: model ranking, feature effect, cross-market, endpoint, and seed-stability figures.

Checkpoints, queue logs, timestamped run directories, and raw per-run predictions are intentionally
omitted. The committed configurations and fixed dataset snapshots reproduce those artifacts.
