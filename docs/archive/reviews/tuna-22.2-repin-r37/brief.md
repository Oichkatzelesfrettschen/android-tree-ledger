Read AGENTS.md first, then the repository's own AGENTS.md if present.
Repository worktree: . (android-tree-ledger, branch tuna-22.2-repin-r37, PR 8). Run `git -C . diff 5a33a27961f1609c50387a3e8bf94b8968758a15...HEAD` and `git -C . log 5a33a27961f1609c50387a3e8bf94b8968758a15..HEAD`.
Change no file; never commit, push, or touch a device; spawn no subagents. Print the report as your answer.

Claims to check, each with its falsifier:
1. pinned.xml moves exactly three projects: system/core to 2fce7e2945f29f9566ddcfc95dd82f434d487e79 (upstream lineage-22.2), system/memory/lmkd to 4d82030b123d52803a510cce6154d7f2dbdf4de6 (upstream refs/heads/dev/m8/lineage-22.2), device/samsung/tuna to 1978c7f5f0fda43f9f7b6c039b7c4a99ec81f7fb (upstream refs/heads/dev/tuna/lineage-22.2). Falsifier: any other changed attribute, or a SHA that is not the tip of the named branch (`git ls-remote https://github.com/Oichkatzelesfrettschen/<repo> <ref>`).
2. repos.tsv matches pinned.xml for every owner-branch project in the tuna manifest, including the new lmkd row. Falsifier: a pinned owner-fork project (remote gh or oich-ledger, owner Oichkatzelesfrettschen) with no repos.tsv row or a differing SHA.
3. checks/results/tuna_lineage-22.2.tsv rows for the three paths are byte-identical to `sh checks/verify_one.sh URL REF SHA PATH SCRATCH` output. Falsifier: a rerun that differs.
4. No local path, host name, serial or IP appears in the diff or commit message.
Report: numbered findings with file:line, severity (blocking / non-blocking / nit), and the evidence.