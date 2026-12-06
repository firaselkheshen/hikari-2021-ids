# AI audit

Target: at least 4 real errors in AI output, at least one entry per member, each with root cause, fix and evidence.

## A1. Normal copies of attack flows kept as "conflicting labels" (Firas El Kheshen)

- AI output: the Week 2 code generated with Codex in our earlier repository (`results/STEP2.md`, `src/baseline.py`) treated the 34,246 feature vectors that carry both labels as ambiguous traffic. It kept both labels and grouped the copies in the same split.
- Why it was wrong: the AI only looked at counts and never at the identifier columns. Every one of those vectors has a normal row and an attack row with the same source IP, source port, destination IP and destination port. It is the same connection recorded twice. Keeping the normal copy means every detected attack also raises a false alert on its twin, which capped recall at 8.6% under the 1% false-positive budget.
- How it was found: during the review of the earlier repository that Firas asked Claude to do on 3 December 2026.
- Fix: `src/prepare_data.py` drops the 34,995 normal rows that copy an attack row and keeps the attack label. This matches the "reduce to a single label" option in the Week 1 spec.
- Evidence: the script prints "Copied vectors with an attack row on the same 5-tuple: 100.00%". On the new split the logistic baseline reaches PR-AUC 0.637 (bootstrap 95% CI 0.622 to 0.650) and 31.4% recall at 1% FPR. The old split is different, so the two numbers are not directly comparable.

## A2. (Maxence Pinard)

To fill with an error you actually caught and verified.

## A3. (Tristan Perrot)

To fill with an error you actually caught and verified.

## Earlier errors already recorded in the old repository (author still to confirm)

- First logistic baseline stopped at `max_iter=500` with a ConvergenceWarning. Fixed with `max_iter=1000`.
- First 1% threshold produced 730 false alerts when 729 was the maximum. Fixed by taking the threshold from sorted normal scores with a strict `>`.

