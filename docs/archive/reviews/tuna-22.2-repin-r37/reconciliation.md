# Review round 1 reconciliation (head 8a66740)

1. codex 1 and agy 1, blocking: repos.tsv lacks rows for twenty owner-fork projects that pinned.xml names (18 on
   lineage-22.2 under remote gh, external/strace on dev/m8/lineage-22.2, external/jhead on lineage-18.1 under remote
   oich). Boundary: claim 2 in the brief overstated the file's scope. repos.tsv records refs a tree pushed; the m8 22.2
   file lists none of the 18 either, and the ledger does not record which tree pushed them. All 18 tips carry owner
   commits (GitHub compare against LineageOS lineage-22.2: ahead 1-14, three diverged; four have no LineageOS branch).
   8629058 added the rows and its revert drops them; a provenance record for the inherited 32-bit fork set is separate work.
   The rows this PR keeps (system/core, system/memory/lmkd, device/samsung/tuna) are refs the tuna round-37 work pushed.
2. codex 2 and 3, blocking: verify_one.sh and git ls-remote returned FAIL-ls-remote. Refuted: the codex read-only
   sandbox resolved no DNS ("Could not resolve host: github.com"); agy's networked rerun and the author's rerun return
   PASS-tip rows byte-identical to the committed ones, and ls-remote returns the three pinned SHAs.
3. codex 4: confirmed; the diff and messages carry no local path, host, serial or IP.
4. agy 2, non-blocking: matrix.tsv:66 still names device/samsung/tuna at 60251fe and has no tuna rows for system/core
   or lmkd. Boundary: the tuna repins (PRs 6 and 7) left matrix.tsv unchanged; its refresh spans every device row.
5. Advisor: the lmkd and system/core tips moved, and the m8 22.2 manifest pins both. Boundary: verify_one.sh on the m8
   pins (lmkd 0dcb0e6, system/core 6a9aec1) returns PASS-compare, an ancestor of the moved tip, so the m8 gate stays
   green; its committed PASS-tip rows are now stale in class only and refresh with the next m8 repin.
