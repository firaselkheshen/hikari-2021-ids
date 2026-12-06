# Detecting attacks in encrypted traffic from flow statistics (HIKARI-2021)

ESILV Machine Learning project 2026-2027, CCC Group 1: Firas El Kheshen, Maxence Pinard, Tristan Perrot.

## Data

Download `ALLFLOWMETER_HIKARI2021.csv` from Zenodo record 5199540 (https://zenodo.org/records/5199540) and place it in `data/raw/`. The `data/` folder is not tracked by Git.

## Run (Python 3.12)

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python src/prepare_data.py         # Module 1, Maxence: audit, cleaning, EDA figures
python src/baseline.py             # Module 2, Firas: majority and logistic baselines
python src/imbalance.py            # Module 3, Tristan: imbalance handling on the baseline
```

Figures go to `report/figures/` and result tables to `report/results/`. All results are on the validation set. The test set is kept for the final comparison.

## Week 2 choices

- The seven identifier columns (indexes, connection ID, IPs, ports) and `traffic_category` are never used as features.
- 34,995 rows labeled normal repeat an attack row exactly: same 79 features and, for every such vector, an attack row with the same source IP, source port, destination IP and destination port. They are the same connection recorded twice, so we keep the attack label and drop the normal copy. This is the "reduce to a single label" option from our Week 1 spec.
- Exact duplicates are then removed, so no feature vector appears in two splits.
- All `XMRIGCC CryptoMiner` flows are NetBIOS broadcasts (ports 137 and 138, no reply packets) from one host, and the same host also sends 2,333 normal flows to port 137. The class looks labeled by host, not by behavior, so it is excluded.
- Split: 70% train, 15% validation, 15% test, stratified on `traffic_category`, seed 42.
- Main metric: PR-AUC on the attack class. The alert threshold is set on validation so that at most 1% of normal flows raise an alert.

## Layout

```
requirements.txt    pinned versions
src/                one script per module
report/             report PDF, figures, result tables
ai_governance/      supporting evidence for the AI logs
CONTRIBUTIONS.md    module ownership
PROMPT_LOG.md       important AI prompts
AI_AUDIT.md         AI errors we caught and fixed
```
