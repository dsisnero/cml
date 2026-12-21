# Architecture

CML is a composable concurrency runtime built on Crystal fibers. It models
synchronization as first-class events: values representing potential operations
that can be composed and raced before committing.

## Core model

- **Events** (`CML::Event(T)`) expose `try_register` and never block the
  registering fiber. Registration returns a cancellation proc.
- **Transactions** (`CML::TransactionId`) track blocked operations and support
  safe cancellation and kill-safe cleanup.
- **Pick / sync** provide the atomic commit point: one event in a choice wins,
  and losing registrations are cancelled.
- **Channels** (`CML::Chan(T)`) are synchronous rendezvous channels with
  non-blocking send/receive registration and poll helpers.
- **Combinators** include `choose`, `wrap`, `guard`, `with_nack`/`nack`,
  `always`, `never`, `timeout`, `at_time`, and `select` sugar.
- **Timer wheel** (`src/timer_wheel.cr`) schedules timeout events with O(1)
  cancellation and runs callbacks outside its lock.

## Source layout

- `src/cml.cr` — core event, transaction, channel, pick, and combinator runtime.
- `src/cml/` — synchronization variables (`IVar`, `MVar`, `CVar`, `Mailbox`,
  `Barrier`), multicast, RPC, IO/socket/process wrappers, Linda tuple space,
  execution contexts, harnesses, and helper modules.
- `src/timer_wheel.cr` — timeout scheduling.
- `src/trace_macro.cr` — compile-time optional tracing (`-Dtrace`) routed
  through `tracing.cr`.
- `src/ext/` — IO wait compatibility shims.
- `spec/` — behavior, policy, stress, and compatibility specs.
- `benchmarks/`, `examples/`, `docs/` — measurements, runnable examples, and
  user/developer documentation.

## Concurrency and execution contexts

CML runs on cooperative Crystal fibers by default. Crystal 1.21+ enables
execution contexts and thread-safe `Sync` primitives by default; explicit
`CML::ExecutionContext` use is for measured CPU-bound parallelism. Crystal
1.19–1.20 needs `-Dpreview_mt -Dexecution_context` to opt in.

## IO and cancellation

Crystal `IO` objects are not generally thread-safe. Runtime networking and IO
paths therefore use CML event wrappers (`CML::Socket.*`, `CML::PrimitiveIO.*`,
`CML::IOEvents`) rather than direct socket reads/writes. Cancellation is
fiber-safe: transactions are removed and cancelled atomically, and cleanup
callbacks run at most once.

## References

- [Overview and event semantics](overview.md)
- [Crystal CML manual](cml_manual.md)
- [SML/NJ CML reference docs](cml/README.md)
- [Debugging guide](debugging_guide.md)
