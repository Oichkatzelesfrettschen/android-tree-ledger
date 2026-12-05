# Reconciliation: android-tree-ledger #6, round 1

Head under review: 847085829867. Reviewer: codex (gpt-daybreak-blue-latest, high); owner choice 2026-12-05. Fix commits: 02658dd, d1c12e7, 7d051de.

| # | Finding | Disposition | Evidence |
|---|---|---|---|
| 1 | verify_one.sh accepts a commit from another ref when the named ref is absent | Boundary: verifier semantics, separate topic | checks/verify_one.sh:14 |
| 2 | Flashed-image provenance claim lacks retained evidence | Fixed in the PR body: the claim narrows to remote reachability plus the flashed kernel; the boot partition hash is the retained kernel evidence | PR body |
| 3 | repos.tsv omits frameworks/av | Fixed in d1c12e7 | row SHA f0a90efe equals pinned.xml |
| 4 | Retained counts do not show the claimed failed check and retry | Fixed in the PR body: the claim describes the final 1147-PASS file only | results file |
| 5 | 719 order-only row replacements | Fixed in 02658dd: rows keep origin order; 7 semantic changes remain | git diff origin/main |
| 6 | README frameworks/base line stale; commit body line over 72 columns | README fixed in d1c12e7; the pushed commit body stays (no force push) | |

Added after review: 7d051de moves kernel/samsung/tuna to 146ed77, the kernel flashed on 2026-12-05; sh checks/verify_one.sh on that pin prints the committed row.
