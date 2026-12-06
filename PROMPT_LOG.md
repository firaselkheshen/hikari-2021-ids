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
