# Crystal Concurrent ML (CML)

A minimal, composable, and correct **Concurrent ML runtime for Crystal** -
built from first principles using events, channels, and fibers.

> Concurrent ML (CML) is a message-passing concurrency model introduced by John
> Reppy. It extends synchronous channels with **first-class events** that can be
> composed, chosen, or canceled safely.

[![Crystal CI](https://img.shields.io/badge/Crystal-1.0+-brightgreen.svg)](https://crystal-lang.org)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Compatibility Note:** On Crystal 1.21+, execution contexts and thread-safe
`Sync` primitives are enabled by default; the process-default context still has
parallelism 1. Use an explicit `CML::ExecutionContext` only for measured,
CPU-bound work that benefits from parallelism. Crystal 1.19–1.20 requires
`-Dpreview_mt -Dexecution_context` to opt into the same behavior.

---

## 1. Overview

This library provides a small but complete CML implementation in pure Crystal.
It adds a higher-level event layer on top of Crystal's built-in channels and
fibers.

**Core features:**

*   `Event(T)` abstraction for synchronization
*   Atomic commit cell (`Pick`) ensuring only one event in a choice succeeds
*   `Chan(T)` supporting synchronous rendezvous communication
*   Event combinators: `choose`, `wrap`, `guard`, `nack`, `timeout`
*   Fully deterministic, non-blocking registration semantics
*   Fiber-safe cancellation and cleanup

**Design principles:**

* **One pick, one commit**: Exactly one event in a choice succeeds
* **Zero blocking in registration**: `try_register` never blocks
* **Deterministic behavior**: Predictable regardless of scheduling
* **Memory safe**: No recursion in structs, proper cleanup

---

## 2. Recent Stability Updates

Recent runtime fixes focused on kill-safe parity, timeout reliability, and
lock contention reduction:

*   `TransactionId` cleanup/cancel paths are race-safe and cleanup callbacks run
  at most once.
*   `cancel_transactions_for` removes transactions under lock and performs cancel
  outside lock.
*   `TimeoutEvent` uses per-transaction timer ids and `TimerWheel` scheduling, so
  cancellation cannot leak across concurrent waiters.
*   `TimerWheel` runs callbacks outside its internal mutex to avoid
  callback-under-lock deadlocks and reduce contention.
*   `CVar#set!` resumes only active waiters, preventing stale committed/cancelled
  transactions from being resumed.
*   Blocking specs were hardened with explicit event timeouts to fail fast instead
  of hanging indefinitely.
*   Distributed tuple transport now uses CML socket events
  (`CML::Socket.send_evt`/ `recv_evt`) instead of direct `TCPSocket`
  reads/writes.
*   A repository policy spec (`spec/io_safety_policy_spec.cr`) enforces that
  distributed tuple transport does not regress to direct socket IO calls.

## 2.1 Parallel IO Safety Policy

Crystal `IO` objects are not generally safe for concurrent access from multiple
threads. In this codebase:

* Concurrent runtime IO paths must use CML event wrappers (`CML::Socket.*`,
  `CML::PrimitiveIO.*`) instead of direct `IO`/`TCPSocket` calls.
*   Transport layers should treat each socket as owned by transport fibers and
  communicate via channels/mailboxes.
*   If you add/modify distributed tuple transport, keep
  `spec/io_safety_policy_spec.cr` passing.

---

## 3. Installation

Add this to your `shard.yml`:

```yaml
dependencies:
  cml:
    github: your-username/cml.cr
```

Then run:

```bash
shards install
```

---

## 4. Quickstart

### After/Timeout Helper

```crystal
CML.after(1.second) { puts "Timeout reached!" }
```

### Spawning a Worker and Getting Its Thread ID

```crystal
tid_evt = CML.spawn_evt { compute_something() }
tid = CML.sync(tid_evt)
CML.sync(CML.join_evt(tid))
```

### Pipeline with Channels

```crystal
ch1 = CML::Chan(Int32).new
ch2 = CML::Chan(String).new

CML.after(0.seconds) { ch1.send(42) }
CML.after(0.seconds) { ch2.send("done") }

CML.sync(CML.choose([ch1.recv, ch2.recv]))
```

See the [Cookbook](docs/cookbook.md) for more idioms and patterns.

### Basic Channel Communication

```crystal
require "cml"

# Create a channel for integers
ch = CML::Chan(Int32).new

# Spawn a sender
spawn { CML.sync(ch.send_evt(99)) }

# Receiver waits synchronously
val = CML.sync(ch.recv_evt)
puts val  # => 99
```

### Racing Events with Timeout

```crystal
# Use choose to race a receive against a timeout
evt = CML.choose([
  ch.recv_evt,
  CML.wrap(CML.timeout(1.second)) { |_t| "timeout" }
])
puts CML.sync(evt)  # => "timeout" if no message arrives
```

### Event Composition & DSL Helpers

```crystal
string_evt = CML.wrap(ch.recv_evt) { |x| "Received: #{x}" }
lazy_evt = CML.guard { expensive_computation_evt }
safe_evt = CML.nack(ch.recv_evt) { puts "Event was cancelled!" }

# After/Timeout helper
CML.after(2.seconds) { puts "done after 2s" }

# Spawn a fiber and get its thread id as an event
evt = CML.spawn_evt { 123 }
tid = CML.sync(evt)
CML.sync(CML.join_evt(tid))
```

### IO & Socket Helpers

```crystal
# Non-blocking reads/writes as events
line = CML.sync(CML.read_line_evt(STDIN))
CML.sync(CML.write_evt(STDOUT, "ok\n".to_slice))

# Channel-backed streams (in-process piping)
ch = CML.channel(String)
reader = CML.open_chan_in(ch)
writer = CML.open_chan_out(ch)
CML.sync(CML.write_line_evt(writer, "hello"))
puts CML.sync(CML.read_line_evt(reader)) # => "hello\n"

# TCP/UDP helpers with cancellation support
sock_evt = CML::Socket.connect_evt("example.com", 80)
resp = CML.sync(CML.choose([
  CML.wrap(sock_evt) { |sock| CML.sync(CML::Socket.send_evt(sock, "ping".to_slice)) },
  CML.wrap(CML.timeout(100.milliseconds)) { :timeout },
]))
```

---

## 5. Core API

### Events

*   `CML.sync(evt)` - Synchronize on an event
*   `CML.always(value)` - Event that always succeeds
*   `CML.never` - Event that never succeeds
*   `CML.timeout(duration)` - Time-based event
*   `CML.after(span) { ... }` - Run a block after a delay (helper)
*   `CML.spawn_evt { ... }` - Run a block in a fiber, return the spawned
  thread id as an event
  (helper)

### Combinators

*   `CML.choose(events)` - Race multiple events
*   `CML.wrap(evt, &block)` - Transform event result
*   `CML.guard(&block)` - Lazy event construction
*   `CML.nack(evt, &block)` - Cancellation cleanup

### Channels

*   `CML::Chan(T).new` - Create a synchronous channel
*   `chan.send_evt(value)` - Send event
*   `chan.recv_evt` - Receive event

### Optional helpers

*   `CML.after(span) { ... }`, `CML.spawn_evt { ... }`, `CML.sleep(span)`
*   IO helpers: `read_evt`, `read_line_evt`, `read_all_evt`, `write_evt`,
  `flush_evt`
*   Socket helpers: TCP
  `Socket.accept_evt`/`Socket.connect_evt`/`Socket.recv_evt`/`Socket.send_evt`,
  UDP `Socket::UDP.send_evt`/`Socket::UDP.recv_evt`
*   Channel-backed IO: `open_chan_in`, `open_chan_out`
*   Linda tuple-space implementation in `src/cml/tuple.cr` (`CML::TupleLib`)
    with distributed `join_tuple_space(local_port:, remote_hosts:)` support
    using default port `7001`; `remote_hosts` accepts `host`, `host:port`, and
    bracketed IPv6 forms such as `[::1]:7001`

---

## 6. Advanced Usage

### Nested Choices

```crystal
inner = CML.choose([evt1, evt2])
outer = CML.choose([inner, evt3])
result = CML.sync(outer)
```

### Multiple Concurrent Channels

```crystal
ch1 = CML::Chan(Int32).new
ch2 = CML::Chan(String).new

evt = CML.choose([
  CML.wrap(ch1.recv_evt) { |x| "Number: #{x}" },
  CML.wrap(ch2.recv_evt) { |s| "String: #{s}" }
])
```

### Re-entrant Guards

```crystal
evt = CML.guard do
  if some_condition
    CML.always(:ready)
  else
    CML.timeout(1.second)
  end
end
```

---

## 7. Documentation

* [**Overview & Event Semantics**](docs/overview.md) - Deep dive into event
  semantics and architecture
* [**Architecture**](docs/architecture.md) - Core model and source layout
* [**CML Manual (Crystal)**](docs/cml_manual.md) - Detailed reference mirroring
  the SML/NJ CML docs
* [**SML/NJ CML Reference Docs**](docs/cml/README.md) - Adapted upstream
  structure reference
* [**Examples**](examples/) - Working code examples
* [**Cookbook**](docs/cookbook.md) - Common idioms and patterns
* [**Debugging Guide**](docs/debugging_guide.md) - Tracing and hang diagnosis
* [**Benchmarking Guide**](docs/benchmarking_guide.md) - Running and
  interpreting benchmarks
* [**Development**](docs/development.md) - Repository structure and workflow
* [**Coding Guidelines**](docs/coding-guidelines.md) - Runtime invariants and
  style
* [**Testing**](docs/testing.md) - Commands, flags, and test conventions
* [**PR Workflow**](docs/pr-workflow.md) - Issue tracking and review checklist
* [**Resuming Work**](docs/resuming.md) - Session resume checklist

---

## 8. Running Tests

```bash
CRYSTAL_CACHE_DIR=$PWD/.crystal-cache crystal spec
# Crystal 1.19–1.20 only: enable execution-context specs
CRYSTAL_CACHE_DIR=$PWD/.crystal-cache crystal spec -Dpreview_mt -Dexecution_context
```

---

## 9. Contributing

See [docs/development.md](docs/development.md) for development guidelines,
[docs/pr-workflow.md](docs/pr-workflow.md) for the contribution workflow, and
[AGENTS.md](AGENTS.md) for AI agent contribution rules.

---

## 10. License

MIT License - see [LICENSE](LICENSE) file for details.

---

## 11. Tracing & Instrumentation

CML includes a macro-based tracing system for debugging and performance
analysis:

* **Zero-overhead when disabled**: Tracing is compiled out unless `-Dtrace` is
  passed.
* **Event IDs**: Every event and pick has a unique ID for correlation.
* **Fiber context**: Trace output includes the current fiber (or user-assigned
  fiber name).
* **Outcome tracing**: Commit/cancel outcomes are logged for key CML operations.
* **User-defined tags**: `CML.trace` accepts an optional `tag:` argument for
  grouping/filtering.
* **Flexible output**: Trace output can be redirected to any IO (file, pipe,
  etc) via `CML::Tracer.set_output(io)`.
* **Filtering**: Tracer can filter by tag, event type, or fiber using
  `set_filter_tags`, `set_filter_events`, and `set_filter_fibers`.

Example:

```crystal
CML.trace "Chan.register_send", value, pick, tag: "chan"
CML::Tracer.set_output(File.open("trace.log", "w"))
CML::Tracer.set_filter_tags(["chan", "pick"])
```

See `src/trace_macro.cr` for details.

---

## 12. Debugging Guide

See [docs/debugging_guide.md](docs/debugging_guide.md) for practical tips on
using tracing, tags, and filtering to debug slow, stuck, or incorrect code in
CML.
