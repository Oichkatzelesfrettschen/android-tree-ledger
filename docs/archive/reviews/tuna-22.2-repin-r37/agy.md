Red-teamer: agy, gemini-4-neon-medium, on 8a66740.

**Verdict: Claim 2 is refuted (blocking); Claims 1, 3, and 4 hold.**

Reviewed commit: `8a66740d976386f9c7c6d98030c762a1f54f7f1b` (`tuna-22.2-repin-r37`) against base `5a33a27961f1609c50387a3e8bf94b8968758a15` (clean worktree; network used for read-only `git ls-remote` queries against `https://github.com/Oichkatzelesfrettschen/*` to verify live branch tips and execute `checks/verify_one.sh`).

### Findings

1. **[pinned.xml](devices/tuna/lineage-22.2/pinned.xml#L298-L836) and [repos.tsv](devices/tuna/lineage-22.2/repos.tsv#L1-L16) — Blocking (Claim 2 refuted)**
   - **Mechanism**: Claim 2 states that `repos.tsv` matches `pinned.xml` for every owner-branch project in the tuna manifest, with falsifier "a pinned owner-fork project (remote `gh` or `oich-ledger`, owner `Oichkatzelesfrettschen`) with no `repos.tsv` row or a differing SHA."
   - **Evidence**: `devices/tuna/lineage-22.2/pinned.xml` contains **34** projects with `remote="gh"` or `remote="oich-ledger"` owned by `Oichkatzelesfrettschen`, whereas `devices/tuna/lineage-22.2/repos.tsv` (lines 2–16) contains only **15** rows. **19** projects matching the falsifier have no `repos.tsv` row:
     - One `remote="oich-ledger"` project on `refs/heads/dev/m8/lineage-22.2` (the exact remote and branch pattern of `system/memory/lmkd`, which this commit added):
       - [pinned.xml:836](devices/tuna/lineage-22.2/pinned.xml#L836) — `external/strace` (`platform_external_strace`, `cf84ac9a129d8ea9952db616b4e9b904c4bdde56`).
     - Eighteen `remote="gh"` projects under `Oichkatzelesfrettschen/*` on `upstream="lineage-22.2"` (the exact remote and branch pattern of `system/core`, which PR 7 commit `cce0312` added to `repos.tsv`):
       - `art` ([pinned.xml:298](devices/tuna/lineage-22.2/pinned.xml#L298)), `bionic` (`:299`), `build/soong` (`:300`), `external/cronet` (`:304`), `external/icu` (`:305`), `external/libnfc-nxp` (`:306`), `external/perfetto` (`:307`), `external/protobuf` (`:308`), `external/tensorflow` (`:309`), `hardware/lineage/interfaces` (`:314`), `hardware/qcom-caf/common` (`:315`), `packages/apps/Aperture` (`:341`), `packages/apps/Nfc` (`:342`), `packages/services/BuiltInPrintService` (`:343`), `system/keymaster` (`:345`), `system/netd` (`:347`), `system/tools/hidl` (`:349`), `system/vold` (`:350`).
     - One additional owner-fork project uses `remote="oich"` (`fetch="https://github.com/Oichkatzelesfrettschen"`), outside the `gh|oich-ledger` filter in the falsifier but also absent from `repos.tsv`: `external/jhead` ([pinned.xml:1201](devices/tuna/lineage-22.2/pinned.xml#L1201), `upstream="lineage-18.1"`, `27ecb75f03f8a6c1b1a2f2ff240e918d2cb78754`).
   - **Scope note**: All 15 existing rows in [repos.tsv:2-16](devices/tuna/lineage-22.2/repos.tsv#L2-L16)—including `device/samsung/tuna` (`:2`), `system/core` (`:10`), and the newly added `system/memory/lmkd` (`:11`)—match `pinned.xml` in `owner_repository`, `pushed_ref`, and `sha`. The 19 omissions pre-date this commit, so either `repos.tsv` needs the missing rows or the claim's scope must narrow to the tracked subset.

2. **[matrix.tsv:66](matrix.tsv#L66) — Non-blocking (cross-file drift)**
   - **Mechanism**: [README.md:10](README.md#L10) describes `matrix.tsv` as the cross-repository view of owner repositories, pushed refs, and SHAs.
   - **Evidence**: `matrix.tsv:66` still pins `Oichkatzelesfrettschen/android_device_samsung_tuna` (`tuna/lineage-22.2`, `dev/tuna/lineage-22.2`) at `60251febf844d85375abb6ad5874ae7e9d253130` rather than `1978c7f5f0fda43f9f7b6c039b7c4a99ec81f7fb`, and `matrix.tsv` omits `tuna/lineage-22.2` rows for `system/core` and `system/memory/lmkd`. Earlier repin PRs (PR 6, PR 7) likewise left `matrix.tsv` untouched.

### Confirmed Claims

- **Claim 1 (confirmed)**: XML comparison of `5a33a27961f1609c50387a3e8bf94b8968758a15:devices/tuna/lineage-22.2/pinned.xml` against `HEAD` shows zero added or removed `<project>` elements and only `revision` attribute changes on three lines:
  - [pinned.xml:344](devices/tuna/lineage-22.2/pinned.xml#L344): `system/core` -> `2fce7e2945f29f9566ddcfc95dd82f434d487e79` (`upstream="lineage-22.2"`); `git ls-remote https://github.com/Oichkatzelesfrettschen/android_system_core refs/heads/lineage-22.2` returns `2fce7e2945f29f9566ddcfc95dd82f434d487e79`.
  - [pinned.xml:346](devices/tuna/lineage-22.2/pinned.xml#L346): `system/memory/lmkd` -> `4d82030b123d52803a510cce6154d7f2dbdf4de6` (`upstream="refs/heads/dev/m8/lineage-22.2"`); `git ls-remote https://github.com/Oichkatzelesfrettschen/android_system_memory_lmkd refs/heads/dev/m8/lineage-22.2` returns `4d82030b123d52803a510cce6154d7f2dbdf4de6`.
  - [pinned.xml:1198](devices/tuna/lineage-22.2/pinned.xml#L1198): `device/samsung/tuna` -> `1978c7f5f0fda43f9f7b6c039b7c4a99ec81f7fb` (`upstream="refs/heads/dev/tuna/lineage-22.2"`); `git ls-remote https://github.com/Oichkatzelesfrettschen/android_device_samsung_tuna refs/heads/dev/tuna/lineage-22.2` returns `1978c7f5f0fda43f9f7b6c039b7c4a99ec81f7fb`.
- **Claim 3 (confirmed)**: `python3 -I checks/pins_tsv.py devices/tuna/lineage-22.2/pinned.xml` emits the exact `(URL, REF, SHA, PATH)` inputs for the three paths, and rerunning `sh checks/verify_one.sh URL REF SHA PATH SCRATCH` matches [tuna_lineage-22.2.tsv](checks/results/tuna_lineage-22.2.tsv) byte-for-byte at lines 48 (`device/samsung/tuna`, 173 bytes), 1003 (`system/core`, 148 bytes), and 1033 (`system/memory/lmkd`, 169 bytes).
- **Claim 4 (confirmed)**: Full scan of `git diff 5a33a27961f1609c50387a3e8bf94b8968758a15...HEAD` and `git log --format=fuller 5a33a27961f1609c50387a3e8bf94b8968758a15..HEAD` finds zero local paths, private hostnames, device serials, IP addresses, or worktree names, and all commit-body lines wrap within 72 columns.
