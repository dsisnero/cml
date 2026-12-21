# Testing

## Commands

```bash
make test   # CRYSTAL_CACHE_DIR=$PWD/.crystal_cache crystal spec spec --verbose
make lint   # crystal tool format --check src spec && ameba src spec
```

Run a focused spec with `crystal spec spec/path_spec.cr` (add `--verbose` to see
example names). Set `CRYSTAL_CACHE_DIR=$PWD/.crystal_cache` to keep caches in the
repo.

## Crystal version flags

- Crystal 1.21+ enables execution contexts and thread-safe primitives by
  default.
- Crystal 1.19–1.20 requires the opt-in flags:

```bash
CRYSTAL_CACHE_DIR=$PWD/.crystal_cache \
  crystal spec -Dpreview_mt -Dexecution_context
```

The CI stress workflow runs the distributed tuple stress spec with those flags.

## Test conventions

- Blocking tests must use explicit CML timeout events so failures report quickly
  instead of hanging.
- Avoid random sleeps and timing hacks; synchronize with channels, events, or
  explicit test helpers.
- Do not weaken assertions to make a test pass.
- Tests that require unavailable network or socket privileges should remain
  explicit `pending!` results rather than silently disappearing.
- `spec/io_safety_policy_spec.cr` enforces that distributed tuple transport uses
  CML socket events instead of direct socket IO.
- Some specs are environment-dependent (socket binds, distributed stress) or
  opt-in (tracing). The baseline currently has 2 pending examples; record
  changes in `plans/status.md`.

## Tracing specs

The trace macro spec runs an opt-in subprocess when `RUN_TRACE_SPEC=1` is set:

```bash
RUN_TRACE_SPEC=1 crystal spec spec/trace_macro_spec.cr
```

## Stress workflow

`.github/workflows/tuple-distributed-stress.yml` runs the distributed dining
stress spec with configurable loops, rounds, and base port. Keep stress loops
finite and deterministic.
