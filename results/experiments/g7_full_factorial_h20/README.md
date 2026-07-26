# G7 Forecasting Strategy and Window Synthesis

This directory combines the matched `t+20` evidence from the complete G7 design:

- expanding plus recursive;
- expanding plus direct;
- rolling plus recursive;
- rolling plus direct.

The four reports contain 1,274 completed physical runs and no failures or recursive divergences.
The total includes 42 standalone-LSTM expanding-direct runs beyond the 1,232-run common matrix.
Every comparison uses matched market schedules. Direct forecasts are compared only with recursive
`horizon_step=20`.

## Main Findings

1. Recursive forecasting is substantially stronger than direct endpoint training. It wins 62 of
   70 expanding-window and 65 of 70 rolling-window learned-model comparisons.
2. Expanding history is the safer general policy. It wins 48 of 70 recursive and 55 of 70 direct
   comparisons at horizon 20.
3. DNFS is the meaningful rolling-window exception. Rolling slightly improves its recursive
   results on average and is the best method in France.
4. CNN1D with indicators is the best matched endpoint configuration in Canada, Japan, and the
   United States. DNFS with indicators is best in France and Germany.
5. Persistence remains best in Italy and the United Kingdom.
6. Indicators usually help CNN1D and DNFS, but are neutral or harmful for the other model
   families.

## Best Matched Horizon-20 Results

| Market | Method | Model and features | Improvement over persistence |
| --- | --- | --- | ---: |
| Canada | expanding recursive | indicator CNN1D | 5.95% |
| France | rolling recursive | indicator DNFS | 0.94% |
| Germany | expanding recursive | indicator DNFS | 1.41% |
| Italy | persistence | Close | 0.00% |
| Japan | expanding recursive | indicator CNN1D | 3.69% |
| United Kingdom | persistence | Close | 0.00% |
| United States | expanding recursive | indicator CNN1D | 6.22% |

France and Germany remain near-ties despite learned models ranking first. Canada and the United
States provide the clearest cross-seed learned-model gains.

## Artifact Guide

- `methodology_summary.csv`: physical run accounting by methodology.
- `all_method_h20_metrics.csv`: common endpoint metrics for every method.
- `best_by_market_h20.csv`: best matched endpoint configuration per market.
- `direct_vs_recursive_h20.csv`: paired forecasting-strategy effects.
- `rolling_vs_expanding_h20.csv`: paired window-policy effects.
- `seed_robustness.csv`: five-seed persistence comparisons.
- `indicator_effects_by_method.csv`: feature effects across the four methodologies.
- `plots/`: compact cross-methodology figures.

Return MAPE is not used for ranking. Price RMSE, price MAE, and matched improvement over
persistence are the primary measures.
