# CML Status

This is the live resume entrypoint. Read this first in a new session; follow
only the links needed for the current task.

## Where we are

- **Current focus:** Sync hot-path optimization and benchmark reliability, as
  tracked in [`plans/optimization.md`](optimization.md).
- **Last commit:** `942ca55` — `build: rely on Crystal default execution contexts`.
- **Recent completed work:** parallel-safe event admission, opt-in tracing via
  `tracing.cr`, Crystal 1.21 execution-context defaults, split/combine harnesses,
  EXP-002 OnceChan (discarded; channel topology is not the bottleneck), and
  porting parity adoption (`docs/porting.md`; 1,880 SML source declarations,
  reconciliation report and Crystal target snapshots).

### Next up

1. Repair remaining broken benchmarks (`mailbox_benchmark.cr` references missing
   `mailbox_bounded`/`mailbox_lockfree` files; verify `multicast_benchmark.cr`
   and single-fiber rendezvous in `cml_benchmarks.cr`).
2. B1: lock-free `TransactionId` optimization for the sync base path.
3. B4: timer-wheel batching/optimization for schedule+cancel cost.
4. B3: slot/`AtomicFlag` pooling to reduce `RecvEvt` allocations.
5. A3: choice-free fast path for non-`choose` send/recv.

### Gate baseline

Verified on 2026-12-20 (Crystal 1.22.3):

- `make lint` — passes (format clean, 32 files inspected, 0 failures).
- `make test` — 317 examples, 0 failures, 0 errors, 2 pending.
- `porting audit --config porting.json --language sml` — ok (1,880 rows, 0
  errors; discovery-only warning for 94 test-provider reports).
- `porting reconcile --typed --config porting.json --source-language sml
  --target-language crystal --target-include src` — 1,880 mappings (287
  matched, 478 ambiguous, 1,115 unmapped; 1,203 `missing_signature` diagnostics).

## References

- [`plans/optimization.md`](optimization.md) — baseline measurements, experiment
  log, and active priority order.
- [`plan.md`](../plan.md) — historical phase roadmap; includes older duplicate
  sections, so do not treat its status tables as current.
- [`plans/refactor.md`](refactor.md),
  [`plans/refactor_review.md`](refactor_review.md), and
  [`plans/refactor_final.md`](refactor_final.md) — verified review findings and
  design debt.
- [`plans/cml_choose_unification_plan.md`](cml_choose_unification_plan.md) —
  choose/select typing and overload history.
- [`docs/development.md`](../docs/development.md) — repository layout,
  submodules, and workflow.
- [`docs/porting.md`](../docs/porting.md) — porting parity workflow, ledger
  files and local commands.
