# Development

## Purpose and reference sources

This repository is a fresh Crystal implementation of Concurrent ML aligned
with SML/NJ CML semantics.

- `smlnj/` is a pinned submodule used to check SML/NJ CML semantics and tests.
- `crystal/` is a pinned Crystal compiler checkout used as a compatibility
  reference for Crystal versions/APIs.
- Neither submodule is modified as part of CML changes. They are reference
  checkouts, not vendored runtime dependencies.

## Repository structure

- `src/cml.cr` — core runtime (events, transactions, channels, combinators).
- `src/cml/` — sync variables, IO/networking, multicast, tuple space, RPC,
  harnesses, and helpers.
- `src/timer_wheel.cr`, `src/trace_macro.cr` — scheduling and tracing.
- `spec/` — Crystal specs, including IO safety policy and distributed stress.
- `benchmarks/`, `examples/`, `scripts/` — measurements and demos.
- `docs/` — user and contributor documentation.
- `plans/status.md` — live session handoff; `plans/` holds detailed plans and
  experiments; `history/` holds ephemeral archived planning docs.

## Setup and commands

```bash
make install   # shards install
make update    # shards update
make format    # format src and spec
make lint      # format check + ameba
make test      # run specs
make clean     # remove examples/temp/build artifacts
```

The Makefile sets `CRYSTAL_CACHE_DIR` to `.crystal_cache` by default so build
artifacts stay inside the checkout. Keep scratch files under `temp/`.

## Workflow

1. Resume from [`plans/status.md`](../plans/status.md) and
   [`docs/resuming.md`](resuming.md).
2. Track work with `bd` (beads); see [pr-workflow.md](pr-workflow.md).
3. Keep registration non-blocking, preserve the one-commit invariant, and
   avoid introducing direct concurrent `IO` calls.
4. Run `make lint` and `make test`, then refresh `plans/status.md` and commit
   atomically.

## Benchmarks and debugging

- [Benchmarking guide](benchmarking_guide.md)
- [Debugging guide](debugging_guide.md)
- [Testing](testing.md)
- [Coding guidelines](coding-guidelines.md)
