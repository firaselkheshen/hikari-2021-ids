# Contributions

| Module | Owner | Files | Shared work |
|---|---|---|---|
| 1. Data audit, preprocessing and sensitivity | Maxence Pinard | `src/prepare_data.py`, `src/sensitivity.py`, `report/figures/category_counts.png`, `report/figures/feature_boxplots.png`, `report/results/sensitivity.csv` | Optional `df` argument of `load_splits` in `src/evaluation.py` (merged through Firas's pull request #2, since he owns that file). Report: dataset, exploration, cleaning choices, data limitations, sensitivity to the cleaning choices |
| 2. Baseline, evaluation protocol and generalization | Firas El Kheshen | `src/evaluation.py`, `src/baseline.py`, `src/generalization.py`, `report/results/validation_baselines.csv`, `report/results/leave_one_attack_out.csv` | Report: problem formalisation, split, metrics, baseline results, limits of the Week 2 baseline, comparison with the baseline, attack types never seen in training, plan for Week 4; README |
| 3. Advanced models and imbalance | Tristan Perrot | `src/imbalance.py`, `src/models.py`, `report/results/validation_imbalance.csv`, `report/results/grid_forest.csv`, `report/results/forest_params.json`, `report/results/validation_models.csv` | Report: imbalance results, tuned random forest, MLP and soft voting; requirements.txt |

The Week 2 code of all three modules was brought over in one commit by Firas (`0061a47`). In Week 3 each member worked on their own branch and merged it through their own pull request: #1 Tristan (`week3/models`), #2 Firas (`week3/generalization`), #3 Maxence (`week3/sensitivity`).
