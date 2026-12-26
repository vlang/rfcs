- Topic Name: kujo_ideas_port
- Start Date: 2026-12-25
- RFC PR: [vlang/rfcs#00000](https://github.com/vlang/rfcs/pull/00000)
- V Issue: [vlang/v#00000](https://github.com/vlang/v/issues/00000)

# Summary

Survey recent Kujo language, runtime, compiler, CLI, and standard-library ideas
(1.11.0 plus `[Unreleased]` and December 24-25 commits on `main` @ `61784cb`,
as of 2026-12-25) and map the ones that fit V's existing design to concrete V
compiler and stdlib changes. Each idea is scoped, tied to its upstream Kujo
source, and marked as already covered, proposed, or deferred.

This RFC is a port map, not a commitment to copy Kujo semantics verbatim. V
keeps its static typing, C/native backends, autofree/ownership model, and
opt-in analysis modes.

# Motivation

Kujo ships well-documented, contract-tested ideas for secure AI scripting,
machine-readable CLI output, bounded connection pools, checked loop lowering,
atomic publication, and startup-size reduction. Re-reading those against V's
current tree avoids duplicate work and surfaces small additions with immediate
practical value for `vlib/db`, `vlib/json2`, `vlib/v/errors`, and the compiler.

Several Kujo ideas already exist in V under different names, and three are
being implemented in sibling worktrees. Recording the dedupe explicitly keeps
independent contributors from colliding.

# Already covered in V ("previous")

| Kujo idea | V counterpart | Status |
| --- | --- | --- |
| Checked unsafe, zero unsafe sites | `-checked-unsafe`, SSA bounds checks | Implemented |
| Machine-readable compiler diagnostics | `vlib/v/errors/json.v`, `v -json` | Implemented |
| FIFO waiters, deadlines, expiry | `vlib/db/pool.v` (`PoolConfig`/`PoolStats`) | Implemented |
| Lexical dense-map key order | `vlib/json2/encode.v` (`encode_map`) | Implemented |
| Bounded queues and backpressure | `vlib/x/async`, `vlib/x/executor` | Implemented |
| No-follow directory traversal | `vlib/os/walk_linux.c.v` (`O_NOFOLLOW`) | Implemented |
| Confined filesystem handles | sibling `v-go-a2-osroot` (Go `os.Root`) | In flight |
| `v fix`, goroutine leak profile | sibling `v-go-ideas` | In flight |
| Zero-unsafe inventory, forbid gate | `v-unsafe-report`, `vlib-unsafe-audit` | In flight |

Tail-size and startup-relocation work in Kujo (compact static tables, packed
glibc relocations, startup clustering) overlaps existing V binary-size and
`-cc` backend tuning; it is tracked below only where it touches concrete
stdlib tables.

# Guide-level explanation

## Tier A: small, high-fit ports

### A1. Bounded database pool acquisition budget and stage timings

Kujo 1.11.0 added optional per-call acquisition budgets, bounded FIFO wait
queues with separate overload counters, opt-in bounded stage timings, and
rejection of expired leases at the final handoff after connection setup or
health checks (`CHANGELOG.md` `[1.11.0]`).

`vlib/db/pool.v` already has `PoolConfig`, `PoolStats`, `PoolWaiter`, and FIFO
`waiters`, plus `conn_max_lifetime` / `conn_max_idle_time` expiration. Extend
it with:

- `PoolConfig.acquire_budget` and `wait_queue_limit` (zero keeps current
  unbounded behavior), returning a distinct overload error when full.
- `PoolStats.overload_count`, `acquire_timeouts`, and optional `stage_timings`
  (wait, connect, health-check) behind an opt-in flag so default stats do not
  change shape.
- A final handoff check in the acquisition path: re-run `pool_slot_expired`
  before returning a slot so a lease that aged out during connection setup
  or health checking is refused rather than handed to the caller.

### A2. Redacted secrets and strict HTTP replay

`docs/SECURE_AI_SCRIPTING.md` defines `secret(...)` values that print and
serialize redacted, `reveal(...)` as the sole plaintext unwrap at provider
boundaries, strict replay cassettes that never fall through to the network, an
endpoint prefix allowlist, and `--deny-private-net` egress control.

Add `vlib/x/secret` with a redacting wrapper (`secret[T]`, `reveal(s)`) whose
`str()` and JSON encoding never leak the inner value, and `vlib/x/httpreplay`
with strict cassette lookup, credential-free cassette headers, and a size
ceiling. Compose these with an endpoint prefix allowlist and a private-network
denial check in `vlib/net/http` so callers can confine AI-style requests
without a process-global switch.

### A3. Stream dense map keys in lexical order

Kujo commit `7b07818` streams dense dictionary keys in lexical order without
building a sorted map. `vlib/json2/encode.v:502-534` currently allocates
`[]EncoderMapKey[K]` and calls `keys.sort(a.name < b.name)` for every map.

For dense string-key maps, offer a borrowed-key path that iterates keys in
lexical order (or selects the next smallest remaining key without copying the
whole map into sorted records), preserving the existing integer-key lexical
comparison and UTF-8 byte ordering. Keep the current sorted slice as the
fallback for sparse and non-string keys.

### A4. Packed offset static tables and lazy timezone parsing

Kujo 1.11.0 stores Unicode case folding, property aliases, HTML named
entities, and native function names in compact offset arrays without per-key
pointers, and parses bundled IANA timezone data on first use instead of
linking pre-parsed tables (`CHANGELOG.md` `[1.11.0]`). Related commits
`391e6e2`, `dedbe52`, and `e27df3f` pack object tables and cluster startup
code to cut Linux relocation work.

Map this to V's static data users:

- `vlib/strings` and `vlib/v/token`: replace pointer-heavy lookup tables with
  offset-indexed `u16`/`u32` arrays and binary or direct offset lookups.
- `vlib/time`: parse the bundled IANA timezone database lazily on first
  timezone lookup and cache the parsed result behind a once-guard.

The change is internal: public APIs and lookup results stay identical.

### A5. Zero-unsafe site inventory and forbid-unsafe gate

Kujo 1.11.0 forbids `unsafe` Rust in its own sources and checks a generated
zero-site inventory (`docs/generated/UNSAFE_INVENTORY.md`), with commits
`4b3efab` and `0a73516` completing the inventory.

V already has `-checked-unsafe` and checked native backends. Coordinate with
the in-flight `v-unsafe-report` and `vlib-unsafe-audit` worktrees to expose a
generated site inventory plus a `-forbid-unsafe` gate for projects that want
a hard zero-unsafe contract. This RFC adds no separate tool.

### A6. Stable machine-readable CLI contracts and redacted error envelope

`docs/CLI_MACHINE_READABLE_CONTRACTS.md` locks exit codes by failure class
(usage 2, parse 3, runtime 4, I/O 5, internal 6), reserves `stdout` for JSON
payloads, and defines a versioned `contract_version` plus a structured
diagnostic envelope (`code`, `severity`, `subsystem`, `message`, `help`,
`file`, `line`, `column`, optional `call_stack`) with credentials redacted.

V has `vlib/v/errors/json.v` and `v -json` for compiler diagnostics. Extend
the same diagnostic envelope and a `contract_version` field to tool `--json`
paths, document the exit-code policy for CLI tools, and gate the shapes with
contract tests. Keep human-readable text on `stderr` for non-JSON failures.

## Tier B: strategic follow-ups

- **B1. Checked-loop strength reductions** (`vlib/v/ssa/bounds_check.v`,
  `vlib/v/gen/c/for.v`, native backends): forward prior-element stores through
  guarded unit-stride loops (`5b89189`), hoist negative-index normalization out
  of the positive-index loop (`619f46c`), and factor checked guarded indexed
  reductions (`d3b64ab`) and shared checked recursion plans (`8800dda`) into
  reusable SSA/lowering passes.
- **B2. Handle-relative atomic publication and private cache validation**
  (`vlib/os`): Kujo commits `9af395b` and `4bde98a` publish Windows files
  relative to a directory handle with protected auto-inheritance metadata and
  private staging. Coordinate with sibling worktree `v-go-a2-osroot`; prefer
  one rooted-handle API serving both confined reads and atomic publication.
- **B3. Cooperative scheduler wake-on-completion** (`vlib/x/async`,
  `vlib/goroutines`): Kujo commits `b650b88` and `bfc3678` wake idle
  cooperative waiters on promise completion and avoid async worker startup
  for synchronous checks, replacing periodic polling. Apply the same
  completion-driven wakeup to V's task and promise wait queues.
- **B4. Content-hashed analyzed-module cache shared CLI/LSP** (`vls`,
  `vlib/v/parser`): share immutable, content-hashed parse/analysis entries
  between `v check`/`v vet` and `vls`, published atomically with a bounded
  entry size, following Kujo's `docs/BYTECODE_CACHE.md` publication pattern
  without adopting bytecode artifacts.
- **B5. Shared ignore traversal and chunked streaming output** (`vlib/os`,
  `vlib/regex`): Kujo Find and grep share ignore rules, reuse directory
  descriptors, and emit bounded complete-record output chunks while other
  workers keep scanning. Reuse `vlib/os/walk_linux.c.v` as the shared walker
  for V search tooling and stream matches without full-result buffering.

# Deferred

- **`yield from` generator delegation**: deferred upstream in
  `docs/designs/YIELD_FROM_DECISION.md` (pending a cross-runtime depth/error
  boundary decision). V has no runtime generators, so there is no syntax to
  map.
- **Optional typing with dynamic fallback**: `docs/OPTIONAL_TYPING_DESIGN.md`
  targets gradual typing for a dynamic runtime. V is statically typed; adding
  dynamic fallback would undermine its checker and backend model.
- **Bytecode artifacts, private bytecode cache, and standalone AOT subset**:
  `docs/BYTECODE_ARTIFACTS.md`, `docs/BYTECODE_CACHE.md`, and
  `docs/EXPERIMENTAL_AOT.md` describe a VM/JIT-first runtime. V compiles to
  C and native backends, so its analogue is the B4 source-analysis cache, not
  portable bytecode or a second executable format.
- **Kujo core AI runtime and provider loop**: `docs/AI_RUNTIME.md` is tied to
  Kujo's capability model and hosted provider contracts. V keeps AI providers
  in packages; only the redaction and replay contracts (A2) are ported.

# Implementation status

The following V PRs implement the first wave of this map (all opened on
2026-12-25 against `vlang/v` `master`):

- A1. Pool admission budgets and stage timings: [vlang/v#36223][pr36223]
- A2. `x.secret` and `x.httpreplay`: [vlang/v#36220][pr36220]
- A3. In-place lexical map-key sorting in `json2`: [vlang/v#36225][pr36225]
- B5 (literal subset). Pure-literal regex byte search: [vlang/v#36221][pr36221]

[pr36223]: https://github.com/vlang/v/pull/36223
[pr36220]: https://github.com/vlang/v/pull/36220
[pr36225]: https://github.com/vlang/v/pull/36225
[pr36221]: https://github.com/vlang/v/pull/36221

Additional dedupe checks after the first wave closed two more items:

- A5: `v unsafe-report` ([vlang/v#34821](https://github.com/vlang/v/pull/34821))
  and unnecessary-unsafe vetting
  ([vlang/v#34909](https://github.com/vlang/v/pull/34909)) already cover the
  site inventory and audit side of Kujo's zero-unsafe rule.
- A4 (timezone half): `vlib/time/zoneinfo.c.v` already loads and caches IANA
  time zone data on demand, so only the compact static-table half remains.
- B2: rooted filesystem handles are being landed by the Odin port
  ([vlang/v#36201](https://github.com/vlang/v/pull/36201)) and the sibling
  `v-go-a2-osroot` worktree; keep one shared API.
- B1: V's C backend already emits tight `idx < len` loops with direct data
  pointer access (and `array_get` under `-checked-unsafe`), so Kujo's VM
  guarded-index reductions have no direct C codegen counterpart.
- B4: `vls/diag_cache.v` already implements a versioned, bounded,
  content-hashed persistent diagnostics cache shared between `v check` and
  the language server, covering this item.
- A4 (static-table half): `vlib/unicode/tables.v` already ships compact
  generated `fold_map`, `fold_full_map`, and case-range arrays; combined with
  on-demand `vlib/time/zoneinfo.c.v`, A4 needs no new table work.

Kujo `main` advanced to `59ece306` (2026-12-25 15:18Z) with serious-scripting
hardening. Commit `366b72a` isolates synthetic HTTP capture from strict
replay and bounds transferred inputs; that tightens A2 with a cassette size
ceiling and strict-mode store rejection, folded into [vlang/v#36220][pr36220].
Other new commits (`0344f5a`, `47d68cf`, `ff4a078`) concern host process
envelopes and on-demand record batches in Kujo's scripting runtime, outside
V's core language scope.

# Reference

- [Kujo repository @ 61784cb](https://github.com/kujolang/kujo/tree/61784cb)
- [Kujo CHANGELOG.md](https://github.com/kujolang/kujo/blob/61784cb/CHANGELOG.md)
- [Kujo ROADMAP.md](https://github.com/kujolang/kujo/blob/61784cb/ROADMAP.md)
- [Secure AI Scripting](https://github.com/kujolang/kujo/blob/61784cb/docs/SECURE_AI_SCRIPTING.md)
- https://github.com/kujolang/kujo/blob/61784cb/docs/CLI_MACHINE_READABLE_CONTRACTS.md
- [AI Runtime](https://github.com/kujolang/kujo/blob/61784cb/docs/AI_RUNTIME.md)
- [Bytecode Cache](https://github.com/kujolang/kujo/blob/61784cb/docs/BYTECODE_CACHE.md)
- https://github.com/kujolang/kujo/blob/61784cb/docs/designs/YIELD_FROM_DECISION.md
- V tree @ `ee8d86da82`: `vlib/db/pool.v`, `vlib/json2/encode.v`,
  `vlib/v/errors/json.v`, `vlib/v/ssa/bounds_check.v`, `vlib/v/gen/c/for.v`,
  `vlib/os/walk_linux.c.v`, `vlib/x/async`, `vlib/x/executor`.
- Related RFCs: [vlang/rfcs#41](https://github.com/vlang/rfcs/pull/41),
  [vlang/rfcs#46](https://github.com/vlang/rfcs/pull/46),
  [vlang/rfcs#56](https://github.com/vlang/rfcs/pull/56),
  [vlang/rfcs#57](https://github.com/vlang/rfcs/pull/57).
