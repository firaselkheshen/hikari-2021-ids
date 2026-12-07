# AI audit

Target: at least 4 real errors in AI output, at least one entry per member, each with root cause, fix and evidence.

## A1. Normal copies of attack flows kept as "conflicting labels" (Firas El Kheshen)

- AI output: the Week 2 code generated with Codex in our earlier repository (`results/STEP2.md`, `src/baseline.py`) treated the 34,246 feature vectors that carry both labels as ambiguous traffic. It kept both labels and grouped the copies in the same split.
- Why it was wrong: the AI only looked at counts and never at the identifier columns. Every one of those vectors has a normal row and an attack row with the same source IP, source port, destination IP and destination port. It is the same connection recorded twice. Keeping the normal copy means every detected attack also raises a false alert on its twin, which capped recall at 8.6% under the 1% false-positive budget.
- How it was found: during the review of the earlier repository that Firas asked Claude to do on 3 December 2026.
- Fix: `src/prepare_data.py` drops the 34,995 normal rows that copy an attack row and keeps the attack label. This matches the "reduce to a single label" option in the Week 1 spec.
- Evidence: the script prints "Copied vectors with an attack row on the same 5-tuple: 100.00%". On the new split the logistic baseline reaches PR-AUC 0.637 (bootstrap 95% CI 0.622 to 0.650) and 31.4% recall at 1% FPR. The old split is different, so the two numbers are not directly comparable

## A2. The "twins kept" variant did not keep the twins (Maxence Pinard)

- AI output: the first version of `make_variant` in `src/sensitivity.py`, generated with Codex for P11 in `PROMPT_LOG.md`, removed duplicates with `drop_duplicates(features)`, copied from `prepare_data.py`.
- Why it was wrong: in `prepare_data.py` that line runs after the twins are gone, so it only removes exact copies. In the `twins_kept_as_normal` variant it runs while the twins are still there, and a twin has the same 79 features as its attack row. pandas kept the first row of each pair and dropped the other one, so the variant no longer contained the normal copies it was meant to test, and some attack rows disappeared with them. The AI reused the line without checking what it did on data that still had both labels.
- How it was found: Maxence added the number of validation flows and attacks to each row of the output. The twins variant had fewer validation attacks than the Week 2 cleaning, although keeping rows should never remove attacks, and its PR-AUC was close to the clean result, which did not fit what we found in A1.
- Fix: `make_variant` now removes duplicates on `features + ["Label"]`, so only rows that repeat both the features and the label are dropped and each normal twin stays next to its attack row. The `val_flows` and `val_attacks` columns were kept in the output as a check.
- Evidence: in `report/results/sensitivity.csv` the twins variant has 5,162 validation attacks, the same as `week2_clean`, and 58,739 validation flows against 53,602. With the twins really kept, PR-AUC drops from 0.831 to 0.325 and recall at 1% FPR from 55.8% to 0.8%

## A3. Backpropagation reference with the wrong title (Tristan Perrot)

- AI output: when Tristan asked for the original backpropagation paper for the MLP (P9 in `PROMPT_LOG.md`), Codex gave "Rumelhart, D. E., Hinton, G. E. and Williams, R. J. (1986). Learning internal representations by error propagation. Nature, 323, 533-536."
- Why it was wrong: the reference mixes two different 1986 publications by the same authors. "Learning internal representations by error propagation" is the chapter in Rumelhart and McClelland (eds.), Parallel Distributed Processing, Vol. 1, MIT Press, pages 318 to 362. The Nature paper on pages 533 to 536 of volume 323 is "Learning representations by back-propagating errors". The AI joined the title of one to the journal and pages of the other, so the reference pointed to a paper that does not exist.
- How it was found: before putting the reference in the README, Tristan looked up the DOI on the Nature website. The page for volume 323, page 533 shows a different title.
- Fix: we cite the Nature paper with its real title: Rumelhart, D. E., Hinton, G. E. and Williams, R. J. (1986). Learning representations by back-propagating errors. Nature, 323, 533-536. doi:10.1038/323533a0. The README keeps the short form "Rumelhart, Hinton and Williams, 1986, Nature 323", and the full reference goes in the report bibliography.
- Evidence: doi:10.1038/323533a0 resolves to "Learning representations by back-propagating errors", and the PDP chapter is listed separately under the MIT Press book. Since then we check every reference the AI gives us against its DOI or publisher page before we cite it.

## Earlier errors already recorded in the old repository (author still to confirm)

- First logistic baseline stopped at `max_iter=500` with a ConvergenceWarning. Fixed with `max_iter=1000`.
- First 1% threshold produced 730 false alerts when 729 was the maximum. Fixed by taking the threshold from sorted normal scores with a strict `>`.

