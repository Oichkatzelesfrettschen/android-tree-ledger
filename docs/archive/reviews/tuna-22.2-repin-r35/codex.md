# Review report — PR 6 at `8470858298670fcd99eab5ee9ee7c9d19af79450`

Verdict: **CHANGES REQUESTED.** The six manifest edits are internally coherent, but the repository ledger and retained validation do not support every pull-request claim.

## Ranked findings

1. **SERIOUS — [proved] The verifier accepts a commit from a different ref when the manifest’s named ref is unavailable.**

   `checks/verify_one.sh:14` converts every failed named-ref lookup into `ref=-`. Lines 18–23 then search every head and tag and may return `PASS-tip-noref`.

   The defect occurs in the submitted evidence:

   - `devices/tuna/lineage-22.2/pinned.xml:1194` names `refs/tags/android-15.0.0_r32` for `trusty/kernel`.
   - `checks/results/tuna_lineage-22.2.tsv:1138` instead records `PASS-tip-noref` on `refs/heads/android15-qpr2-release`.

   This behavior falsifies full ref agreement and weakens the README invariant at `README.md:50`. Preserve the distinction between an omitted upstream, an absent named ref, and a transport failure. A missing explicit ref must remain `FAIL-ref-absent` or `FAIL-ls-remote`.

2. **SERIOUS — [hypothesis] The flashed-image provenance claim lacks retained evidence.**

   `pr-body.md:3,7` says the six revisions came from the flashed round-35 build tree. The cited results prove remote reachability, not build-tree identity.

   `rg -n 'round[- ]35|<six new SHAs>' .` found the revisions only in `pinned.xml`, `repos.tsv`, and the verifier results. It found no sanitized `repo manifest -r` capture, manifest digest, or image-to-source record.

   The static pin changes are proved. Their relationship to the flashed image remains a hypothesis. Retain a sanitized build-tree manifest or its digest and six-row comparison.

3. **SERIOUS — [proved] `repos.tsv` omits the changed `frameworks/av` fork.**

   `devices/tuna/lineage-22.2/pinned.xml:310` and `checks/results/tuna_lineage-22.2.tsv:282` name the new `frameworks/av` SHA and `dev/m8/lineage-22.2` ref. `devices/tuna/lineage-22.2/repos.tsv:1-12` contains zero `frameworks/av` rows.

   This omission violates `README.md:8`, which says each track’s `repos.tsv` lists every pushed ref. Other track ledgers contain corresponding `frameworks/av` rows. Add the row or narrow the documented ledger contract.

4. **SERIOUS — [computed] The retained result counts do not preserve the claimed failed check.**

   `pr-body.md:8` reports 1,146 PASS results, one `FAIL-ref-absent`, and a successful retry. The retained file contains 1,147 PASS rows and zero FAIL rows:

   ```text
   57 PASS-compare
   1 PASS-fetch
   1088 PASS-tip
   1 PASS-tip-noref
   ```

   `cut -f2 ... | sort | uniq -d` produced no duplicate path. `checks/results/tuna_lineage-22.2.tsv:1147` contains only the successful `trusty/device/x86/generic-x86_64` row.

   The file supports a final 1,147-PASS state. It does not support the claimed transient failure or retry sequence. Retain both attempts with attempt identifiers, or revise the validation claim to describe only the final result.

5. **MODERATE — [computed] Parallel output causes 719 order-only row replacements.**

   The authoritative patch reports:

   ```text
   726 726 checks/results/tuna_lineage-22.2.tsv
   6   6   devices/tuna/lineage-22.2/pinned.xml
   5   4   devices/tuna/lineage-22.2/repos.tsv
   ```

   The total is exactly **737 additions and 736 deletions**. A sorted multiset comparison of the 726 removed and added result rows found only seven semantic substitutions: six intended pins and the unrelated `trusty/kernel` status/ref change. The other 719 pairs are reordered rows.

   `checks/verify_pinned.sh:11-13` emits concurrent `xargs -P` output without canonical sorting. The churn therefore reflects completion order, not line endings or timestamps.

   Remove the order-only churn. If canonical ordering becomes an intentional format change, land the generator and complete regeneration in a separate formatting commit.

6. **LOW — [proved] Documentation and commit detail miss the current state and house format.**

   - `README.md:60` still says `frameworks/base` keeps the m8 pin, while `pinned.xml:311` names `dev/tuna/lineage-22.2`.
   - `pr-body.md:8` omits the exact standalone retry command and tool versions required by the pull-request rules.
   - `git show -s --format='%s%n%b' HEAD` found a 369-character commit-body line; the workspace rule caps commit-body lines at 72 columns.

## Claim disposition

- **Claim 1 — [proved/hypothesis]: partial.** The manifest changes exactly six projects, with coherent remotes and upstream refs. Every new SHA has a retained `PASS-tip` row. The flashed-build relationship remains unproved.
- **Claim 2 — [proved]: confirmed.** Exact searches found zero `vendor/samsung`, `vendor/ti`, private transport, absolute home path, hostname, serial, or raw IPv4 entries in the patch.
- **Claim 3 — [computed]: falsified.** All 1,147 result path/SHA pairs match `pinned.xml`, but `frameworks/av` is absent from `repos.tsv`, `trusty/kernel` uses another ref, and the retained counts contain zero failures.
- **Claim 4 — [computed]: confirmed and explained.** The exact patch is 737/736. Most churn is nondeterministic row ordering.

## Missing cases and conjecture

- **Error path — [proved]:** named-ref absence and transport failure collapse into the permissive no-ref path at `checks/verify_one.sh:14`.
- **Concurrency — [proved]:** parallel verifier completion order reaches the tracked artifact at `checks/verify_pinned.sh:12-13`.
- **Ownership — [proved]:** the changed `frameworks/av` owner ref lacks its required ledger row.
- **Cleanup — [proved]:** this data-only change introduces no runtime cleanup path.
- **Related conjecture — [hypothesis]:** other `checks/results/*.tsv` files regenerated with parallel jobs can receive equivalent order-only churn. Two runs with deliberately staggered verifier completion falsify this if their raw bytes remain identical; comparing raw output before and after a final deterministic sort is the cheapest test.

`sh -n` and `shellcheck -S error` passed for both verifier scripts. The exact diff adds no comments, so the workspace comment-evidence and product-name rules have no changed comment to assess. The checkout remained unchanged.