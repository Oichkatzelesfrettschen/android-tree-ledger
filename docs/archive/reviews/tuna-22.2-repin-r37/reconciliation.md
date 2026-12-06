# Review round 1 reconciliation (head 8a66740)

1. codex 1 and agy 1, blocking: repos.tsv lacked rows for twenty owner-fork projects that pinned.xml names (18 on
   lineage-22.2 under remote gh, external/strace on dev/m8/lineage-22.2, external/jhead on lineage-18.1 under remote
   oich); README.md:8 states repos.tsv lists every pushed ref of the tree. Fixed in 8629058; verify_one.sh reports
   PASS-tip for all twenty.
2. codex 2 and 3, blocking: verify_one.sh and git ls-remote returned FAIL-ls-remote. Refuted: the codex read-only
   sandbox resolved no DNS ("Could not resolve host: github.com"); agy's networked rerun and the author's rerun return
   PASS-tip rows byte-identical to the committed ones, and ls-remote returns the three pinned SHAs.
3. codex 4: confirmed; the diff and messages carry no local path, host, serial or IP.
4. agy 2, non-blocking: matrix.tsv:66 still names device/samsung/tuna at 60251fe and has no tuna rows for system/core
   or lmkd. Boundary: the tuna repins (PRs 6 and 7) left matrix.tsv unchanged, and its refresh is a separate change
   across every device row.
