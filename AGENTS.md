# Crystal CML (CML)

> **How to resume:** read [`plans/status.md`](plans/status.md) first and use its
> **Where we are** block (current focus + ordered "Next up"), then run
> `make lint` and `make test`. Details:
> [docs/resuming.md](docs/resuming.md). Do not re-derive state from git.

A minimal, composable **Concurrent ML (CML) runtime for Crystal**, aligned with
SML/NJ CML semantics. The `smlnj/` submodule is the semantics reference; the
`crystal/` submodule is a pinned Crystal compiler reference. This is a fresh
Crystal implementation, not a line-by-line port.

## Commands

```bash
make install   # shards install
make update    # shards update
make format    # crystal tool format src spec
make lint      # crystal tool format --check src spec && ameba src spec
make test      # crystal spec spec --verbose
make clean     # remove compiled examples, temp/*, and build_system artifacts
```

Crystal 1.19–1.20 requires `-Dpreview_mt -Dexecution_context` for specs that
exercise execution contexts; Crystal 1.21+ enables them by default. See
[docs/testing.md](docs/testing.md).

## Docs

- [Resuming work](docs/resuming.md)
- [Architecture](docs/architecture.md)
- [Development](docs/development.md)
- [Coding Guidelines](docs/coding-guidelines.md)
- [Testing](docs/testing.md)
- [PR Workflow](docs/pr-workflow.md)
- [Overview and event semantics](docs/overview.md)
- [CML manual](docs/cml_manual.md)
- [Cookbook](docs/cookbook.md)
- [Debugging guide](docs/debugging_guide.md)
- [Benchmarking guide](docs/benchmarking_guide.md)
- [SML/NJ CML reference docs](docs/cml/README.md)
- [Porting parity ledger](docs/porting.md)

## Principles

1. **One pick, one commit.** Exactly one branch of `CML.choose` succeeds.
2. **No blocking in registration.** Only `CML.sync(evt)` blocks a fiber;
   `try_register` must stay non-blocking.
3. **Preserve fiber and thread safety.** Synchronize shared state, avoid
   races, and never assume Crystal `IO` is safe for concurrent thread access.
4. **Stay minimal and idiomatic.** Prefer the Crystal standard library; the
   only runtime dependency is optional tracing via `tracing.cr`.
5. **Tests are deterministic.** Use explicit timeout events instead of sleeps
   or timing hacks, and never weaken assertions to make a test pass.

## Session continuity

`plans/status.md` is the single source of truth for where we are. At the start
of every session:

1. Read `plans/status.md` and use its **Where we are** block for the current
   focus, ordered "Next up" list, and last gate results. Follow only the linked
   plan details relevant to the current task; do not load all history.
2. Skim `git log --oneline -10` and `git status` to confirm the working tree.
3. Run `make lint` and `make test` before changes. Compare results with the
   recorded baseline in `plans/status.md`.

See [docs/resuming.md](docs/resuming.md) for the full checklist.

### Keeping the plan resumable

- `plans/status.md` starts with a **Where we are** block; refresh it when a
  feature or experiment completes.
- Keep the live status entrypoint within **200 lines / 16,000 UTF-8 bytes**.
  Move detailed checklists, measurements, and history into linked files under
  `plans/`, preserving evidence and updating links. `plans/status.md` may be
  shorter than that limit; check with `wc -l -c plans/status.md`.
- Read only linked plan pages needed for the current task. `plan.md` and
  `plans/optimization.md` hold detailed history and measurements, not live
  handoff state.

### Definition of done

A change is complete only when all of the following are true, committed as one
atomic commit:

1. Implementation or documentation change is complete and scoped.
2. Specs cover new behavior or regressions; existing assertions are not
   weakened.
3. Gates pass: `make format` (or clean tree), `make lint`, and `make test`.
   Environment-dependent pending specs are reported, not hidden.
4. Relevant docs and examples are updated.
5. `plans/status.md` is refreshed (current focus + next up + gate results).
6. Any intentional divergence or limitation is documented in the change and
   commit message.

### Commit message

Use `<type>: <summary>` with one of `feat`, `fix`, `docs`, `test`, `refactor`,
`perf`, `opt`, `build`, or `chore`. Add bullets for what changed, and include
gate results and any divergences or follow-up issues in the commit body.

## Task tracking

This project uses **bd (beads)** for issue tracking. See
[docs/pr-workflow.md](docs/pr-workflow.md) for the workflow. Do not create
markdown TODO lists or duplicate tracking systems. Store ephemeral AI planning
documents in the existing `plans/` or `history/` directories, not the repo root.

## Concurrent IO limitation

Crystal `IO` objects are not generally thread-safe for concurrent access from
multiple threads. Concurrent runtime IO paths must use the CML event wrappers
(`CML::Socket.*`, `CML::PrimitiveIO.*`) instead of direct `IO`/`TCPSocket`
calls. Distributed tuple transport must keep using CML socket events;
`spec/io_safety_policy_spec.cr` enforces this. Keep thread-safety stress tests
disabled until a safe IO story exists; document the limitation when showing
examples with parallel execution contexts.
