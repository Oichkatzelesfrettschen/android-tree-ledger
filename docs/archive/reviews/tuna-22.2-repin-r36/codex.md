VERDICT: changes-requested

1. `devices/tuna/lineage-22.2/pinned.xml:344` — `system/core` pins `e4739494`, but `devices/tuna/lineage-22.2/repos.tsv:1-14` lacks its pushed-ref row. An archive or reconstruction driven by `repos.tsv` omits this owner branch and cannot account for the pinned commit. Severity: blocking.

All four SHAs match retained fetch records for their named branches. PASS-tip row order is unchanged. The diff contains neither local paths, private hosts, nor serials.