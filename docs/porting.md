# Porting parity ledger

This repository uses the `porting` parity workflow to track the SML/NJ CML
reference under `smlnj/libraries/cml/src` against the Crystal implementation
under `src`.

The source side is discovery-only SML: the pinned `tree-sitter-sml` grammar
extracts signatures as interfaces, structures/functors as namespaces, types,
constructors/exceptions and lexically qualified values/functions. No typed SML
adapter exists, so `reconcile --typed` reports `missing_signature` diagnostics
for SML rows and matches them against the typed Crystal target.

## Files

- `porting.json` — source and target roots, SQLite store, reconciliation inputs
  and file-backed planning scope.
- `plans/parity_rules.yml` — SML-to-Crystal naming rules.
- `plans/inventory/sml_baseline.json` — committed ledger seed/export.
- `plans/inventory/sml_scope.json` — tracked source IDs for planning.
- `plans/generated/parity/sml/` — source/target snapshots and reconciliation
  report.
- `plans/project/` — live SQLite store (ignored, local state).

## Commands

Set `PORTING_GRAMMAR_DIR` to a directory containing `libtree-sitter-sml` and
`libtree-sitter-crystal` (for local development, the sibling `porting` checkout
builds them into its `grammars/` directory).

```sh
# Refresh the seed, audit discovery, and reconcile against Crystal.
"$PORTING_BIN" baseline --config porting.json --language sml \
  --out plans/inventory/sml_baseline.json
"$PORTING_BIN" audit --config porting.json --language sml
"$PORTING_BIN" reconcile --typed --config porting.json \
  --source-language sml --target-language crystal --target-include src \
  --rules plans/parity_rules.yml

# Inspect prioritized structural gaps.
"$PORTING_BIN" worklist --config porting.json --limit 20

# Export the live SQLite ledger after updates/completions.
"$PORTING_BIN" export --config porting.json \
  --out plans/inventory/sml_baseline.json
```

Reconciliation rewrites the planning scope inline in `porting.json`; keep the
large scope in `plans/inventory/sml_scope.json` by replacing the inline array
with that relative path after regenerating, as the initial adoption did.

## Current scope

The baseline tracks all 94 `.sml`/`.sig`/`.fun` files under
`smlnj/libraries/cml/src` (1,880 declarations). The legacy
`smlnj/libraries/cml/cml-lib/old-cml.sml` compatibility shim is outside this
scope because that old source file is syntactically incomplete (a missing
closing parenthesis around its `wrapAbort` definition).
