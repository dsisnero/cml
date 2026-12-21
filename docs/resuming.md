# Resuming Work

This is the first thing to read in a new session. It takes a few minutes to get
back to a known-good state.

## 1. Read where we are

- [`plans/status.md`](../plans/status.md) — start at the **Where we are** block.
  It names the current focus, the ordered "Next up" list, the last commit, and
  current gate results. Inspect its size before a full read, then follow only
  the linked detail relevant to this task. Do not re-derive state from git
  history.
- Open linked plan pages only as needed: `plans/optimization.md` for active
  experiments and measurements, and the `plans/refactor*.md` pages for open
  review findings.

## 2. Confirm the working tree

```bash
git log --oneline -10
git status
```

The last commit should match the one recorded in `plans/status.md`, committed
atomically. If the tree is dirty, finish or stash before starting.

## 3. Confirm a clean baseline

```bash
make lint
make test
```

Lint and tests must pass before changing anything. Compare any drift with the
**Where we are** and gate baseline in `plans/status.md`; recorded drift may be
the next feature to fix.

Crystal 1.19–1.20 users should also run the execution-context specs with
`-Dpreview_mt -Dexecution_context` as described in
[testing.md](testing.md).

## 4. Pick the next feature

Take the first item in the **Next up** list. When `bd` is available, check
`bd ready --json` and claim an issue with `bd update <id> --status in_progress`
(for the workflow, see [pr-workflow.md](pr-workflow.md)).

For each feature:

1. Read the relevant source and specs, plus the upstream reference under
   `smlnj/` when semantics are involved.
2. Write or update tests first (red → green); never weaken assertions.
3. Satisfy the **Definition of done** in `AGENTS.md` (implementation, tests,
   gates, docs, `plans/status.md` refresh, documented divergence).
4. Commit atomically using the `<type>: <summary>` convention in `AGENTS.md`.

## If the plan is split

Keep `plans/status.md` within **200 lines / 16,000 UTF-8 bytes**. It holds only
the live handoff, next feature, gate counts, and links; check with
`wc -l -c plans/status.md` after updates. Before either limit is crossed, move
detailed checklists, references, and feature history into linked pages under
`plans/`, preserving evidence and updating relative links/anchors.

Read only linked pages needed for the current feature; do not read every
archive at resume time or append long completed-feature narratives back to the
entrypoint.

## Environment notes

- `crystal/` and `smlnj/` are reference submodules pinned by the repository.
  Do not edit them for CML changes; use them to check compiler behavior and
  SML/NJ semantics.
- If Git reports `bad object HEAD` or a submodule fails during `git status` /
  `git pull`, check for missing pack `.idx` files and rebuild them from intact
  `.pack` files:

  ```bash
  git index-pack <pack-file>.pack
  ```

  Move the generated `.idx` next to the `.pack` with the same basename.
- Crystal 1.19–1.20 needs `-Dpreview_mt -Dexecution_context` for parallel
  execution-context specs; Crystal 1.21+ enables them by default.
