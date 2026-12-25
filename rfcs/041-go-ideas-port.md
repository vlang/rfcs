- Topic Name: go_ideas_port
- Start Date: 2026-12-25
- RFC PR: [vlang/rfcs#00000](https://github.com/vlang/rfcs/pull/00000)
- V Issue: [vlang/v#00000](https://github.com/vlang/v/issues/00000)

# Summary

Survey recent Go language, toolchain, runtime, and standard-library ideas
(Go 1.24 through Go 1.27, plus open proposals as of 2026-12-25) and map the
ones that fit V's existing design to concrete V changes. Each idea is scoped,
tied to its upstream Go source, and marked as already covered, implemented,
or deferred.

This RFC is a port map, not a commitment to copy Go semantics verbatim. V
keeps its own syntax, autofree/ownership model, and opt-in analysis modes.

# Motivation

Go's six-month release cadence and public proposal process produce
well-specified, production-tested ideas for goroutine scheduling, deterministic
concurrency testing, toolchain modernizers, trace inspection, and safe
stdlib APIs. Re-reading them against V's current tree avoids duplicate work
and surfaces small additions with immediate practical value, especially for
V's M:N `vlib/goroutines` scheduler and test suite.

# Already covered in V ("previous")

| Go idea | V counterpart | Status |
| --- | --- | --- |
| `go`, `defer`, channels, `select`, interfaces, `err is` | Core language; V3 generic methods (`doc/docs.md`) | Implemented |
| `sync.WaitGroup.Go` (Go 1.25) | `WaitGroup.go(f fn ())` (`vlib/sync/waitgroup.c.v`) | Implemented |
| `unique` interning (Go 1.24/1.25) | `vlib/intern` string pools | Implemented (strings only) |
| `weak` pointers, `runtime.AddCleanup` (Go 1.24) | `builtin.gc_weak_reference`, `sync.arc.weak` | Implemented (partial) |
| `encoding/json/v2`, `jsontext` (Go 1.25/1.27) | `vlib/json2` (json2 + json5) | Implemented |
| Portable `simd` (Go 1.27, #78902) | Fixed-width `vlib/simd` + ARM64 NEON lowering | Implemented |
| `crypto/hpke` (1.26), `crypto/mldsa` (1.27), `uuid` (1.27) | `vlib/x/crypto/hpke`, `vlib/x/crypto/mldsa`, `vlib/uuid` | Implemented |
| `log/slog.NewMultiHandler` (1.26) | `vlib/log/slog` `MultiHandler` | Implemented |
| `strings.CutLast`, `bytes.CutLast` (1.27) | `vlib/strings/cut.v` | Implemented |
| CSRF token protection | `vlib/veb/csrf`; `Sec-Fetch-Site` header in `vlib/net/http` | Implemented (token-based) |
| `runtime/trace` | `vlib/trace` manual spans + Chrome trace export | Implemented (partial) |
| Structured concurrency / cancellation | RFC 004 `sync.TaskGroup` | RFC only, docs |

# Guide-level explanation

## Tier A: small, high-fit ports

### A1. GC-reachability goroutine leak profile

Go 1.26 introduced an experimental `goroutineleak` profile, graduated to
general availability in Go 1.27 (proposal
[#74609](https://github.com/golang/go/issues/74609)). A leaked goroutine is
blocked on a concurrency primitive (channel, mutex, cond) that is unreachable
from any runnable goroutine, so it can never be unblocked. The runtime detects
this using GC reachability with zero overhead when the profile is inactive.

V has an M:N user-level scheduler in `vlib/goroutines` with channels and
parking primitives, so an opt-in `goroutines.leak_report()` can apply the same
reachability criterion without changing the runtime hot path:

```v ignore
import goroutines

if report := goroutines.leak_report(); report.len() > 0 {
	eprintln(report.format())
}
```

This complements `-race` and V's `-autofree`/`-ownership` leak checking by
catching *logical* deadlocks rather than unreachable memory.

### A2. `v fix` analyzer-driven modernizers

Go 1.26 rewrote `go fix` on top of the same analyzer framework as `go vet`,
adding push-button modernizers and `//go:fix inline` directives for
source-level API migrations. V has `v vet` and `v fmt` but no AST-based
auto-fix pipeline (`v.migrations` is for database schema migrations).

Add `vlib/v/fix` and a `v fix [-w] <path>` command that collects
position-based, non-overlapping source edits from named fixers:

```sh
v fix ./src          # list proposed modernizations
v fix -w ./src       # apply them
```

Initial fixers target V idioms, e.g. rewriting `wg.add(1); go fn() { ...
wg.done() }()` into `wg.go(fn() { ... })`.

### A3. Virtual-time concurrency test bubbles

Go's `testing/synctest` (experimental in 1.24, GA in 1.25, `Sleep` and
`httptest.NewTestServer` in 1.27; proposal
[#67434](https://github.com/golang/go/issues/67434)) runs a group of
goroutines in an isolated bubble with a virtual clock that jumps forward once
all goroutines in the bubble are blocked.

V gets `vlib/synctest` with `bubble(...)`, `sleep(d)`, and `wait()` so tests
of channels, timeouts, and schedulers are fast and deterministic instead of
relying on wall-clock delays. Only APIs routed through the bubble's clock are
virtualized; OS netpoll and real goroutine preemption are explicitly out of
scope and documented.

### A4. `trace.FlightRecorder`

Go 1.25 added `runtime/trace.FlightRecorder`: a lightweight in-memory ring
buffer that continuously records an execution trace so a program can dump the
last few seconds when an error occurs.

V's `vlib/trace` currently keeps an unbounded log of manual spans. Adding a
bounded `FlightRecorder` with `snapshot()` and `write_to(path)` (reusing the
existing Chrome trace JSON export) makes post-mortem diagnosis practical in
long-running services.

### A5. Fetch Metadata CSRF protection

Go 1.25 added `net/http.CrossOriginProtection`, a tokenless CSRF defense that
rejects unsafe cross-origin browser requests using the `Sec-Fetch-Site` header
with origin and pattern bypasses.

V already has token-based `vlib/veb/csrf` and parses `Sec-Fetch-Site` in
`vlib/net/http/header.v`. A new `vlib/veb/crossorigin` package adds the
complementary browser-header layer:

```v ignore
import veb.crossorigin

mut protection := crossorigin.new_cross_origin_protection()
protection.add_trusted_origin('https://example.com')
protection.check(req)!
```

### A6. Small standard-library additions

Deduped, self-contained items:
- `bytes.Buffer.peek(n)` (Go 1.26 `Buffer.Peek`).
- `errors.as_type[T](err)` generic typed extraction (Go 1.26 `errors.AsType`),
  complementing V's existing `err is`.
- `url.clone()` and `url.Values.clone()` (Go 1.27).
- `big.Integer.divide(b, mode)` with `.trunc`, `.floor`, `.round`, `.ceil`
  rounding (Go 1.27 `math/big.Int.Divide`).

Dedupe check skipped `new(expr)` (`&expr` and `$new(T)` exist), self-referential
generic constraints, `strings.cut_last`, `slog.group` (equivalent to
`GroupAttrs`), and `hash.Cloner`/`XOF` (XOF types already exist).

# Tier B: strategic follow-ups

- **B1. `simd/archsimd`** (Go 1.26/1.27,
  [#73787](https://github.com/golang/go/issues/73787)): V's `vlib/simd` is
  portable and fixed-width; an experimental arch-specific layer can expose
  amd64 128/256/512-bit and arm64 Neon vector operations without changing the
  portable API.
- **B2. `os.Root`** (Go 1.24): directory-limited filesystem handles that
  reject `..` and symlink escapes; directly useful for `veb` static file
  serving and sandboxed tooling.
- **B3. `runtime/secret`** (Go 1.26 experimental): volatile secure erasure of
  key buffers and temporaries for forward secrecy, complementing
  `vlib/crypto/subtle` and `-checked-unsafe`.
- **B4. Append-style encoding** (Go 1.24 `encoding.TextAppender` /
  `BinaryAppender`, Go 1.26 `io.ReadAll` improvements): reduce intermediate
  allocations across `vlib/encoding/*` and `vlib/io`.
- **B5. Open Go proposals worth tracking**: cgo without a C toolchain
  ([#81450](https://github.com/golang/go/issues/81450), relevant to V's
  `-checked-unsafe` C interop), `GOOS=none` bare metal
  ([#73608](https://github.com/golang/go/issues/73608)), `GOOS=cosmo`
  ([#51900](https://github.com/golang/go/issues/51900)), `math/decimal`
  ([#82668](https://github.com/golang/go/issues/82668)), `int128`/`uint128`
  ([#9455](https://github.com/golang/go/issues/9455)), typed struct tags
  ([#74472](https://github.com/golang/go/issues/74472)), and type annotations
  ([#84281](https://github.com/golang/go/issues/84281)).

# Deferred

**Green Tea GC** (Go 1.26 default): V uses Boehm GC, `-autofree`, and
`-ownership`, so Go's collector cannot be ported directly. Its small-object
span locality and SIMD scanning results are useful only as tuning references
for `vlib/arena` and Boehm build flags.

# Reference

- [Go 1.26 Release Notes](https://go.dev/doc/go1.26)
- [Go 1.27 Release Notes](https://tip.golang.org/doc/go1.27)
- [Go 1.25 Release Notes](https://go.dev/doc/go1.25)
- [Go 1.24 Release Notes](https://go.dev/doc/go1.24)
- [Go Blog](https://go.dev/blog)
