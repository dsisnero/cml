# PR and Workflow

## Issue tracking with bd (beads)

This repository uses `bd` for all issue tracking. Do not use markdown TODO
lists or external trackers.

```bash
bd ready --json                                     # find unblocked work
bd create "Title" -t bug|feature|task -p 0-4 --json  # create an issue
bd update <id> --status in_progress --json           # claim work
bd close <id> --reason "Completed" --json            # finish work
bd sync                                              # sync before session end
```

When `bd` is unavailable, still keep issues self-contained in the repository's
beads JSONL rather than inventing a second tracking system. Link discovered work
with `discovered-from:<parent-id>` and commit `.beads/issues.jsonl` alongside
code changes so state stays in sync. Run `bd <command> --help` for flags.

## Change workflow

1. Resume from [`plans/status.md`](../plans/status.md) and confirm the tree is
   clean.
2. Claim or create the issue; keep it self-contained (summary, files,
   implementation steps, example/edge cases).
3. Implement with tests; run `make format` if needed, then `make lint` and
   `make test`.
4. Update docs/examples and refresh `plans/status.md`.
5. Commit atomically. Use `<type>: <summary>` (`feat`, `fix`, `docs`, `test`,
   `refactor`, `perf`, `opt`, `build`, `chore`) with bullets describing changes,
   gate results, and any divergence or follow-up.

## Review checklist

- Event registration remains non-blocking and one-commit semantics hold.
- Shared state and IO paths respect fiber/thread-safety rules.
- New behavior has deterministic specs with explicit timeout events.
- Public API changes are documented; no stale links or placeholder tokens.
- `plans/status.md` is accurate and within its size budget.
