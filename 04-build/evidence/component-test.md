# Component test: policy limits and blocker sets

This is a deterministic test of `04-build/harness/find_blockers.py`. It is not an official model eval.

The learner reported this test as conducted independently of the official evals. It was reproduced in the course environment on 22 December 2026, after the first official run, by calling `find_blockers()` with each set of limits in memory. No course file was changed. The payees came from the saved request-reader answers of the first official eval run (`first-run/runs/eval-20261222-222014-*.json`). No new model call was made.

Each cell compares the blocker set the rules found with the set in `04-build/evals/expected/`.

| Limits set | Harbor | Pemberton | Copperline | Match |
|---|---|---|---|---|
| None | FAIL: missing-document and related-party not found | FAIL: missing-document not found | pass | 1 of 3 |
| Subsidiary share 20 | FAIL: related-party not found | pass | pass | 2 of 3 |
| Subsidiary share 20, related-party amount 250000, ownership 30 | pass | pass | pass | 3 of 3 |
