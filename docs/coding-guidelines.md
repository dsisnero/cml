# Coding Guidelines

## Runtime invariants

- **One pick, one commit:** exactly one event in `CML.choose` may commit.
- **Non-blocking registration:** `try_register` and event constructors must
  not block. Only `CML.sync(evt)` (or explicit blocking helpers) may suspend a
  fiber.
- **Atomic cancellation:** transactions and cleanup callbacks must remain
  race-safe and run cleanup at most once.
- **Fiber safety:** shared mutable state needs explicit synchronization
  (`Mutex`, atomics, or CML primitives). Do not assume preemption.
- **Minimal dependencies:** prefer the Crystal standard library. The existing
  `tracing.cr` dependency is optional and only required when compiling with
  `-Dtrace`.

## Concurrency and IO rules

- Do not assume Crystal `IO` objects are thread-safe. Use CML event wrappers for
  concurrent IO and keep distributed tuple transport on `CML::Socket` events.
- Keep thread-safety stress specs disabled until there is a safe IO design.
- Document the IO limitation when showing examples with parallel execution
  contexts.
- Respect execution-context differences between Crystal 1.19–1.20 and 1.21+.

## Style

- Follow Crystal formatting (`crystal tool format src spec`) and `ameba src spec`.
- Use simple Crystal idioms, snake_case methods, and `_evt` suffixes for
  event-returning operations.
- Keep `Event`, `Pick`/transactions, and `Chan` responsibilities separated.
- Avoid recursive structs; use classes for recursive or self-referential types.
- Prefer explicit timeout events over sleeps or timing hacks in specs and
  examples.

## Documentation

- Update docs when changing public API or behavior.
- Store ephemeral planning documents in `plans/` or `history/`, not the repo
  root.
- Keep `plans/status.md` current and within its 200-line / 16,000-byte budget.
