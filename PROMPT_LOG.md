# Prompt log

Six entries, two per member, in the order they were sent (28 November to 3 December 2026).

## P1. Week 2 pipeline and team workflow (Firas El Kheshen)

- Date and tool: 28 November 2026, Codex (ChatGPT).
- Purpose: get the Week 2 code, the module split and the Git workflow.
- Exact prompt (first message): "We are three students doing a binary classification project on HIKARI-2021 (ALLFLOWMETER_HIKARI2021.csv, `Label` is the target, `traffic_category` is the attack type). Week 2 asks for data cleaning, a majority baseline and a logistic regression baseline, with one module per member. Propose a split of the code into three scripts under src/, with one owner each, and a simple Git workflow (branches, pull requests, who merges) so we don't edit the same files."
- Follow-up prompt: "Put the split, the threshold and the metrics in one shared file so the three scripts evaluate models the same way. The alert threshold must be chosen on validation so that at most 1% of normal flows raise an alert, and the main metric is PR-AUC on the attack class."
- Constraints given: Python 3.12 and scikit-learn only, seed 42, 70/15/15 split stratified on `traffic_category`, test set untouched until the final comparison, identifier columns never used as features.
- Output used: the three-module layout in `CONTRIBUTIONS.md`, the run order in `README.md` and the first version of `src/evaluation.py` (`load_splits`, `threshold_at_fpr`, `metrics`). We kept the one-branch-per-module workflow.

## P2. Data audit and cleaning (Maxence Pinard)

- Date and tool: 29 November 2026, Codex (ChatGPT).
- Purpose: audit the raw file and write the cleaning step of Module 1.
- Exact prompt (first message): "Write src/prepare_data.py for HIKARI-2021. It should load the raw CSV, print the shape, missing and infinite values, constant columns and the number of flows per traffic_category and Label, then exclude the identifier columns (the two unnamed index columns, uid, originh, originp, responh, responp) from the features and save a clean parquet file. Also check whether the same feature vector appears with both labels."
- Follow-up prompt: "About 34,000 vectors appear with both Label 0 and Label 1. What should we do with them so that no vector ends up in two splits?"
- Constraints given: identifiers stay in the file for checks but are never features, every dropped row is counted and printed, output goes to `data/processed/hikari_clean.parquet`.
- Output used: the `audit` function and the exact-duplicate removal in `src/prepare_data.py`. The answer to the follow-up (keep both labels as ambiguous traffic and group the copies in one split) turned out to be wrong and was replaced by `find_twins` (see A1 in `AI_AUDIT.md`).

## P3. Imbalance handling on the baseline (Tristan Perrot)

- Date and tool: 30 November 2026, Codex (ChatGPT).
- Purpose: choose which imbalance techniques to test on the logistic baseline for Module 3.
- Exact prompt (first message): "Attacks are about 10% of the flows in our clean HIKARI-2021 data. Using our logistic baseline (StandardScaler + LogisticRegression) and the evaluate() function from evaluation.py, write src/imbalance.py that compares a few ways of handling the imbalance. Keep it simple, it's Week 2."
- Follow-up prompt: "Drop SMOTE, synthetic flows built from 79 very skewed features are hard to justify for us. Compare only no weights, class_weight='balanced' and random undersampling of the normal class, with everything else identical."
- Constraints given: resampling on the training set only, validation and test untouched, same 1% FPR threshold rule and seed 42 for every variant.
- Output used: `src/imbalance.py` and `results/validation_imbalance.csv`. Undersampling trains in about 1 second instead of 15 to 19 seconds for the same PR-AUC.

## P4. Miner class and feature exploration (Maxence Pinard)

- Date and tool: 1 December 2026, Codex (ChatGPT).
- Purpose: understand why the XMRIGCC CryptoMiner class was almost perfectly separated and describe the features for the report.
- Exact prompt (first message): "In HIKARI-2021 the XMRIGCC CryptoMiner flows are classified almost perfectly. Give me pandas code to check where these flows go (destination IP and port), how many backward packets they have, and what other flows the same source host sends."
- Follow-up prompt: "All miner flows are NetBIOS broadcasts on ports 137 and 138 with no reply, and the same host sends 2,333 normal flows to port 137. Is it defensible to exclude this class? Then add a short description of the features (highly correlated pairs, skewness) and two figures for the report."
- Constraints given: matplotlib only, figures saved to `report/figures/`, log scale for skewed counts and durations.
- Output used: `check_miner`, `describe_features` and `plot_figures` in `src/prepare_data.py`, and the miner paragraph in `README.md`. The decision to exclude the class was ours, after reading the printed counts.

## P5. Reproducibility and imbalance discussion (Tristan Perrot)

- Date and tool: 2 December 2026, Codex (ChatGPT).
- Purpose: make the scripts run the same on our three laptops and prepare the imbalance discussion and Week 3 plan.
- Exact prompt (first message): "Our three scripts run on Python 3.12. Generate a requirements.txt with pinned versions for pandas, numpy, scikit-learn, matplotlib and pyarrow (for parquet) and their dependencies, and write README run instructions that work on macOS and Windows."
- Follow-up prompt: "Here are our validation results for the imbalance comparison [pasted validation_imbalance.csv]. The unweighted logistic regression has the best PR-AUC. Help us explain why class weights do not help a ranking metric, and suggest what to test in Week 3 without touching the test set."
- Constraints given: exact versions only, no package we do not import apart from dependencies, every Week 3 idea evaluated on validation.
- Output used: `requirements.txt`, the "Run (Python 3.12)" section of `README.md` and the outline of the imbalance discussion in the report. We shortened the Week 3 list.

## P6. Review of the earlier repository (Firas El Kheshen)

- Date and tool: 3 December 2026, Claude.
- Purpose: check the Week 2 code before submission and fix what was wrong.
- Exact prompt (first message): "Here is our Week 2 repository (src/, results/STEP2.md). Review it like a strict marker: check the cleaning, the split, the 1% FPR threshold and the metrics, and tell us what is wrong or not justified. Don't rewrite anything yet, list the problems first."
- Follow-up prompt: "Check the conflicting-label vectors against the identifier columns. If the normal and attack rows are the same connection, change prepare_data.py to drop the normal copy, rerun the baselines and add bootstrap confidence intervals and per-category recall to evaluation.py."
- Constraints given: keep the module owners and file names, results on validation only, numbers reported exactly as the scripts print them.
- Output used: `find_twins` in `src/prepare_data.py`, `bootstrap_ci` and per-category recall in `src/evaluation.py`, and the new `results/validation_baselines.csv` (PR-AUC 0.637, 31.4% recall at 1% FPR). The error it revealed is A1 in `AI_AUDIT.md`.

## P7. Week 3 plan and who does what (Firas El Kheshen)

- Date and tool: 4 December 2026, Claude.
- Purpose: turn the Week 3 brief into one task per member that builds on the Week 2 code.
- Exact prompt (first message): "ok week 2 is submitted, for week 3 the brief says at least one tuned model that beats our baseline, one model that wasn't covered in class (with a reference), and some analysis of whether our results actually hold up. we're 3 so we each need our own part. can you suggest a split that reuses evaluation.py so we don't each end up with our own metrics code? also the test set should stay untouched until week 4"
- Follow-up prompt: "Tristan takes the models. for me and Maxence, what kind of test would actually say something about our data instead of more tuning? we already saw in week 2 that the twin rows changed everything"
- Constraints given: same split, seed and 1% FPR threshold as Week 2, validation set only, one script per member under `src/`.
- Output used: the split we kept, with `src/models.py` for Tristan, a test on attack types left out of training in `src/generalization.py` for Firas, and a rerun of the best model on other cleaning choices in `src/sensitivity.py` for Maxence. We dropped its suggestion of a separate threshold per attack category.

## P8. Tuning the random forest (Tristan Perrot)

- Date and tool: 4 December 2026, Codex (ChatGPT).
- Purpose: tune a random forest on the training set without touching validation.
- Exact prompt (first message): "write me a tune_forest function for src/models.py. random forest with 100 trees, gridsearch over max_depth and min_samples_leaf, scoring average_precision since PR-AUC is our main metric. 3 fold stratified cv on train only. save the cv table in report/results and the best params somewhere so the other scripts can reuse them without rerunning the search (it's slow on my laptop)"
- Follow-up prompt: "best is max_depth 20 but None is really close. could the unlimited depth one be overfitting? how do I show that from the grid search for the report"
- Constraints given: `n_jobs=-1`, `random_state=42`, a grid small enough to run in a few minutes, validation never used in the search.
- Output used: `tune_forest` with `return_train_score=True`, `report/results/grid_forest.csv` and `forest_params.json` (depth 20, leaf size 1, CV PR-AUC 0.825). The table shows 1.000 on the training folds against 0.813 in cross-validation for unlimited depth. We wrote the overfitting paragraph in the README ourselves from that table.

## P9. MLP as the model outside the course (Tristan Perrot)

- Date and tool: 6 December 2026, Codex (ChatGPT).
- Purpose: add a model not covered in class and preprocess its inputs properly.
- Exact prompt (first message): "we need one model that wasn't covered in class, I'm thinking the sklearn MLP. our 79 features are super skewed (huge values, long tails) so what preprocessing should go before it? give me a pipeline I can drop into build_models next to the forest"
- Follow-up prompt: "it takes forever to train and I get a ConvergenceWarning. should I use early stopping? also I need a proper reference for backprop for the report, the original paper not a blog post"
- Constraints given: scikit-learn only (no PyTorch), seed 42, evaluated with the same `evaluate()` as the other models.
- Output used: the `mlp` pipeline in `build_models` (log(1 + x), standardization, hidden layers of 64 and 32, early stopping) and the Rumelhart, Hinton and Williams (1986) reference, which we checked ourselves before citing. PR-AUC 0.795 on validation.

## P10. Leave-one-attack-type-out test (Firas El Kheshen)

- Date and tool: 6 December 2026, Claude.
- Purpose: check whether the models catch an attack type they never saw in training.
- Exact prompt (first message): "i want to see if our model can catch an attack type it has never seen. the idea: train without buteforce, then without Bruteforce-XML, then without probing, and check how much of the missing type still gets flagged on validation. can you write src/generalization.py using build_models and best_model_name from models.py? run the logistic regression also so we can compare"
- Follow-up prompt: "the forest gets 0 on bruteforce and bruteforce-XML when they're left out. that seems too bad to be true, is there a bug? like is the threshold computed on the right scores"
- Constraints given: threshold recomputed on validation for each run with the 1% FPR rule, the left-out type kept in validation, recall on the other attack types printed as well.
- Output used: `src/generalization.py` and `report/results/leave_one_attack_out.csv`. The check found no bug: in the same runs the forest still catches 47% to 99.9% of the other attack types at 1% FPR, so the zeros are real. This became the "Attack types never seen in training" section of the README.

## P11. Sensitivity to the cleaning choices (Maxence Pinard)

- Date and tool: 6 December 2026, Codex (ChatGPT).
- Purpose: measure how much the best model depends on the Week 2 cleaning.
- Exact prompt (first message): "for week 3 I'm checking how much our results depend on the week 2 cleaning. I want to retrain the best model on 4 versions of the data: our normal cleaning, twins kept as normal, miner class kept, and Background removed. same split and same threshold rule. can you write src/sensitivity.py reusing find_twins from prepare_data.py?"
- Follow-up prompt: "load_splits only reads the parquet so I can't give it my variants. what's the smallest change that doesn't break baseline.py and imbalance.py"
- Constraints given: the clean parquet file and the output of `prepare_data.py` stay unchanged, same seed and stratified 70/15/15 split.
- Output used: `src/sensitivity.py`, the optional `df` argument of `load_splits` in `src/evaluation.py`, and `report/results/sensitivity.csv`.

## P12. Explaining the sensitivity results (Maxence Pinard)

- Date and tool: 7 December 2026, Claude.
- Purpose: understand the collapse when the twins are kept and write it up for the README.
- Exact prompt (first message): "got the results. keeping the twins as normal takes PR-AUC from 0.831 to 0.325 and recall from 55.8% to 0.8%, the other two variants barely move. I get that it's bad but I can't explain the 0.8% properly. why does recall drop that much at 1% FPR?"
- Follow-up prompt: "ok that makes sense. help me turn it into a short paragraph for the readme, keep the numbers exactly as in sensitivity.csv and don't make it longer than the other week 3 sections"
- Constraints given: numbers from `sensitivity.csv` only, plain English, no claim the runs do not show.
- Output used: the "Sensitivity to the cleaning choices" section of the README. We removed its last sentence, which said the labels of the whole dataset should be re-checked, because nothing in our runs supports it.

## P13. Comparing the best model with the baseline (Firas El Kheshen)

- Date and tool: 7 December 2026, Claude.
- Purpose: write the comparison with the Week 2 baseline for the README and check each claim against the result tables.
- Exact prompt (first message): "all 3 PRs are merged. can you read validation_baselines.csv and validation_models.csv and help me write the part of the readme that compares the forest with the logistic baseline? I want to say the forest is clearly better but only if the confidence intervals back it up. also a short bit before it on why the linear model was limited"
- Follow-up prompt: "you wrote the forest beats the baseline 'on every attack type' but Bruteforce-XML is 1.000 vs 0.981, that's basically the same. also why is the logistic 0.638 here and 0.637 in week 2? did something change"
- Constraints given: numbers copied from the CSV files with their confidence intervals, nothing about the test set before Week 4.
- Output used: the "Limits of the Week 2 baseline", "Comparison with the baseline" and "Plan for Week 4" sections of the README. We changed "every attack type" to "every metric". It could not explain the 0.001 gap between the two logistic runs, which are separate fits in `baseline.py` and `models.py`, so the README uses the Week 3 run for the comparison.

## P14. Final evaluation on the test set (Firas El Kheshen)

- Date and tool: 7 December 2026, Claude.
- Purpose: run the best model once on the test set without leaking anything from it into the choices.
- Exact prompt (first message): "for week 4, we should use the test set. I need src/final_test.py that trains the majority baseline, the logistic and our best model, takes the threshold from the validation set with the 1% FPR rule, and only then scores the test set. same metrics and bootstrap CIs as evaluate(), per category recall, and a confusion matrix figure. it has to run once, no tuning after"
- Follow-up prompt: "should we refit on train + val before testing? more data sounds better?"
- Constraints given: no parameter, threshold or model choice taken from the test set, same split and seed 42, result written once to `report/results/test_final.csv`.
- Output used: `src/final_test.py`, `test_final.csv` and `report/figures/confusion_test.png`. We kept training on the training set only, so the validation threshold stays honest. On test the forest gets PR-AUC 0.827 (95% CI 0.817 to 0.835) against 0.635 for the logistic baseline.

## P15. Which features the forest uses (Tristan Perrot)

- Date and tool: 7 December 2026, Codex (ChatGPT).
- Purpose: see which features drive the random forest and how many we really need.
- Exact prompt (first message): "for week 4 i want to look at which features the forest actually uses. write src/features.py: get feature_importances_ from the tuned forest, save them all to a csv, bar plot of the top 15, then retrain the forest on only the top 5, 10, 20, 40 and all 79 and give pr-auc and recall at 1% fpr on validation for each"
- Follow-up prompt: "wait the ranking comes from a forest trained on train and then I score the subsets on validation. is that leakage or is it fine? I don't want to pick the features with validation and then report validation"
- Constraints given: validation only (the test set belongs to `final_test.py`), same hyperparameters from `forest_params.json`, seed 42.
- Output used: `src/features.py`, `report/results/feature_importance.csv` and `feature_subsets.csv`. The ranking only uses the training set, so the subset scores on validation are fair.

## P16. Test FPR above 1% and other alert budgets (Firas El Kheshen)

- Date and tool: 7 December 2026, Claude.
- Purpose: understand why the false alarm rate on test is above the target and show the trade-off at other budgets.
- Exact prompt (first message): "ran final_test.py. forest on test: FPR 1.06% and logistic 1.09%, but we set the threshold for 1%. is that a bug in threshold_at_fpr or is it expected because the threshold comes from validation?"
- Follow-up prompt: "ok makes sense. 1% is our choice though, a SOC might accept more or less. can you add a table with the recall on test at 0.1, 0.5, 1, 2 and 5% FPR? and I don't want to break the other scripts that call threshold_at_fpr"
- Constraints given: thresholds from validation only, `threshold_at_fpr` keeps working without the new argument, numbers reported exactly as printed.
- Output used: the optional `max_fpr` argument of `threshold_at_fpr` in `src/evaluation.py` and `report/results/test_operating_points.csv`. The small overshoot is expected since the threshold is not tuned on the test flows. At 5% FPR the forest catches 77.5% of attacks and 67.1% of Probing, against 55.6% and 35.1% at 1%.

## P17. Error analysis script (Maxence Pinard)

- Date and tool: 7 December 2026, Codex (ChatGPT).
- Purpose: find out what kind of flows the forest gets wrong.
- Exact prompt (first message): "i'm doing the error analysis. on validation, at the 1% fpr threshold, can you split every flow into normal / false alarm / caught attack / missed attack, count them per traffic_category, and compare flow_duration, fwd_pkts_tot and bwd_pkts_tot between the 4 groups? src/errors.py with build_models, validation only since firas does the test set"
- Follow-up prompt: "the boxplots are useless, flow_duration goes from almost 0 to thousands so everything is squashed. also can you plot the score distribution for each category with the threshold as a line? I want to see where probing ends up"
- Constraints given: validation set only, same threshold rule, figures in `report/figures/`.
- Output used: `src/errors.py`, `report/results/errors_by_category.csv` and `errors_feature_medians.csv`, with the boxplots on log(1 + x) and a log-scale score histogram.

## P18. Reading the feature results (Tristan Perrot)

- Date and tool: 7 December 2026, Claude.
- Purpose: interpret the importances and the top-k results without overclaiming.
- Exact prompt (first message): "top feature is flow_RST_flag_count with 0.068 and with only 10 features the forest gets 0.825 pr-auc vs 0.831 with all 79. can I write that the other 69 features are basically useless? also is the gini importance even reliable when so many of our features are correlated"
- Follow-up prompt: "so should we switch the final model to the 10 feature version? it's simpler"
- Constraints given: claims limited to what `feature_importance.csv` and `feature_subsets.csv` show.
- Output used: the feature paragraph of the report draft. We wrote that the top 10 features keep almost all of the PR-AUC, and did not call the rest useless, since Gini importance splits the credit between correlated features. We kept the 79-feature forest as the final model because it was chosen before the test run, and changing it now would mean choosing after seeing more results.

## P19. Explaining the missed attacks (Maxence Pinard)

- Date and tool: 7 December 2026, Claude.
- Purpose: turn the error counts into a short, accurate paragraph for the report.
- Exact prompt (first message): "results: the forest misses 2,275 of the 3,508 probing flows but only 7 bruteforce and 0 bruteforce-xml. median duration of missed attacks is 0.26s, false alarms 0.26s too, caught attacks 3.5s. and 482 of the 484 false alarms are Benign. what does this tell us? I need 3 or 4 sentences, no overclaiming"
- Follow-up prompt: "you called the missed probes 'stealth scans' but we never checked what kind of scan they are, take that out. and send it in a form I can give firas for the readme"
- Constraints given: only numbers from `errors_by_category.csv` and `errors_feature_medians.csv`, no guess about the attacker's tools.
- Output used: the error analysis paragraph we gave Firas for the README update (`1bda230`): the missed attacks are mostly short Probing flows that look like the Benign flows raising false alarms, so a higher recall on Probing would cost more false alarms. We removed the "stealth scans" wording.
