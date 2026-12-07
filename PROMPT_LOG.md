# Prompt log

Five high-stakes interactions, at least one per member (the brief asks for 4 to 6, the guidelines for 3 to 5). Each entry gives the exact prompt and the constraints we set: expected output, assumptions and leakage guardrails. Routine prompts (syntax, plotting, wording) are not logged.

## P1. Review of the earlier repository (Firas El Kheshen)

- Date and tool: 3 December 2026, Claude.
- Purpose: check the Week 2 code before submission and fix what was wrong.
- Exact prompt (first message): "Here is our Week 2 repository (src/, results/STEP2.md). Review it like a strict marker: check the cleaning, the split, the 1% FPR threshold and the metrics, and tell us what is wrong or not justified. Don't rewrite anything yet, list the problems first."
- Follow-up prompt: "Check the conflicting-label vectors against the identifier columns. If the normal and attack rows are the same connection, change prepare_data.py to drop the normal copy, rerun the baselines and add bootstrap confidence intervals and per-category recall to evaluation.py."
- Constraints given: keep the module owners and file names, no feature vector allowed in two splits, results on validation only, numbers reported exactly as the scripts print them.
- Output used: `find_twins` in `src/prepare_data.py`, `bootstrap_ci` and per-category recall in `src/evaluation.py`, and the new `results/validation_baselines.csv` (PR-AUC 0.637, 31.4% recall at 1% FPR). The error it revealed is A1 in `AI_AUDIT.md`.

## P2. Tuning the random forest (Tristan Perrot)

- Date and tool: 4 December 2026, Codex (ChatGPT).
- Purpose: tune a random forest on the training set without touching validation.
- Exact prompt (first message): "write me a tune_forest function for src/models.py. random forest with 100 trees, gridsearch over max_depth and min_samples_leaf, scoring average_precision since PR-AUC is our main metric. 3 fold stratified cv on train only. save the cv table in report/results and the best params somewhere so the other scripts can reuse them without rerunning the search (it's slow on my laptop)"
- Follow-up prompt: "best is max_depth 20 but None is really close. could the unlimited depth one be overfitting? how do I show that from the grid search for the report"
- Constraints given: `n_jobs=-1`, `random_state=42`, a grid small enough to run in a few minutes, validation never used in the search.
- Output used: `tune_forest` with `return_train_score=True`, `report/results/grid_forest.csv` and `forest_params.json` (depth 20, leaf size 1, CV PR-AUC 0.825). The table shows 1.000 on the training folds against 0.813 in cross-validation for unlimited depth. We wrote the overfitting paragraph in the README ourselves from that table.

## P3. MLP as the model outside the course (Tristan Perrot)

- Date and tool: 6 December 2026, Codex (ChatGPT).
- Purpose: add a model not covered in class and preprocess its inputs properly.
- Exact prompt (first message): "we need one model that wasn't covered in class, I'm thinking the sklearn MLP. our 79 features are super skewed (huge values, long tails) so what preprocessing should go before it? give me a pipeline I can drop into build_models next to the forest"
- Follow-up prompt: "it takes forever to train and I get a ConvergenceWarning. should I use early stopping? also I need a proper reference for backprop for the report, the original paper not a blog post"
- Constraints given: scikit-learn only (no PyTorch), seed 42, evaluated with the same `evaluate()` as the other models, log transform and scaling inside the pipeline so they are fitted on the training set only.
- Output used: the `mlp` pipeline in `build_models` (log(1 + x), standardization, hidden layers of 64 and 32, early stopping) and the Rumelhart, Hinton and Williams (1986) reference, which we checked ourselves before citing. PR-AUC 0.795 on validation.

## P4. Sensitivity to the cleaning choices (Maxence Pinard)

- Date and tool: 6 December 2026, Codex (ChatGPT).
- Purpose: measure how much the best model depends on the Week 2 cleaning.
- Exact prompt (first message): "for week 3 I'm checking how much our results depend on the week 2 cleaning. I want to retrain the best model on 4 versions of the data: our normal cleaning, twins kept as normal, miner class kept, and Background removed. same split and same threshold rule. can you write src/sensitivity.py reusing find_twins from prepare_data.py?"
- Follow-up prompt: "load_splits only reads the parquet so I can't give it my variants. what's the smallest change that doesn't break baseline.py and imbalance.py"
- Constraints given: the clean parquet file and the output of `prepare_data.py` stay unchanged, same seed and stratified 70/15/15 split, no variant touches the test set.
- Output used: `src/sensitivity.py`, the optional `df` argument of `load_splits` in `src/evaluation.py`, and `report/results/sensitivity.csv`.

## P5. Final evaluation on the test set (Firas El Kheshen)

- Date and tool: 7 December 2026, Claude.
- Purpose: run the best model once on the test set without leaking anything from it into the choices.
- Exact prompt (first message): "for week 4, we should use the test set. I need src/final_test.py that trains the majority baseline, the logistic and our best model, takes the threshold from the validation set with the 1% FPR rule, and only then scores the test set. same metrics and bootstrap CIs as evaluate(), per category recall, and a confusion matrix figure. it has to run once, no tuning after"
- Follow-up prompt: "should we refit on train + val before testing? more data sounds better?"
- Constraints given: no parameter, threshold or model choice taken from the test set, same split and seed 42, result written once to `report/results/test_final.csv`.
- Output used: `src/final_test.py`, `test_final.csv` and `report/figures/confusion_test.png`. We kept training on the training set only, so the validation threshold stays honest. On test the forest gets PR-AUC 0.827 (95% CI 0.817 to 0.835) against 0.635 for the logistic baseline.
