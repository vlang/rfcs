- Topic Name: c3_ideas_port
- Start Date: 2026-12-25
- RFC PR: [vlang/rfcs#00000](https://github.com/vlang/rfcs/pull/00000)
- V Issue: [vlang/v#00000](https://github.com/vlang/v/issues/00000)

# Summary

Survey recent C3 language, compiler, toolchain and standard-library ideas (as
of 2026-12-25) and map those that fit V's design to concrete V changes. Each
idea is scoped, tied to its upstream C3 source, and marked as implemented,
proposed, or deferred.

This RFC is a port map, not a commitment to adopt C3 syntax or semantics
verbatim. V intentionally keeps its own syntax, autofree model, and opt-in
analysis modes.

# Motivation

C3 0.8.6 (2026-11-11) and 0.8.7 (2026-12-09), the unreleased 0.8.8
`releasenotes.md`, and open design issues describe small, well-specified
compiler improvements: static analysis, pinpoint contracts, feature
declarations, target queries, dependency maps, and interrupt handlers. Many of
these fit directly on top of V's existing `-ownership`, `-autofree`,
`@[...]` attribute and `-d` comptime machinery.

Re-reading them also avoids duplicate work: several C3 ideas already exist in
V under other names, and others depend on features V does not have or has
explicitly deferred.

# Already covered in V ("previous")

| C3 idea | V counterpart | Status |
| --- | --- | --- |
| `$embed_dir` (#3634) | `vlib/v/parser/embed_dir.v`, `embed_file`, `io.fs` | Implemented |
| `attrmacro` default param values (#3289) | RFC 013 typed attribute defaults | Implemented |
| `-M <file>` dependency map (#1926) | `-MD/-MF/-MJ/-M`, `x.imp` (`fix/imp-depfile`) | Partial |
| `@param` in/out/inout/own/drop/init | `-ownership`, `@[noescape]`, `@[must_use]` | Partial |
| `@require`/`@ensure` | `requires`/`ensures` keyword clauses (`parser/contracts.v`), `v verify` | Implemented; pinpoint messages + `@return?` missing |
| static analysis (0.8.7/0.8.8) | `-ownership`, `-autofree`, `v verify`, `-strict-arena` | Partial |
| `float16`/`bfloat` C backend (0.8.7) | `f16`/`f16b` WIP on `feat/rust-ideas-port` | WIP |
| stdlib `hkdf`, UUID v7, dirs, `csv` | `crypto/hkdf`, `uuid`, `os.*_dir()`, `csv` | Implemented |
| `$feat`/`$featdef` | `$if flag ?` + `-d` | Partial |
| `defer`, `foreach`, `?`/`!`, `any` | `defer`, `for`, `?T`/`!T`, sum types | Implemented |

Where the table is abbreviated:

- C3 issue numbers refer to `https://github.com/c3lang/c3c/issues/<n>`.
- `$embed_dir` is implemented on master in `vlib/v/parser/embed_dir.v` with
  pattern matching and compression options, alongside `embed_file` and
  `io.fs` embedded trees (`feat/embed-dir-fs`, commit `311e9486c1`).
- `attrmacro` default parameter values map to typed custom attribute schema
  defaults in RFC 013 and `vlib/v/types/checker.v`.
- `-M <file>` maps to V's internal `-MD/-MF/-MJ/-M` C-object depfiles plus
  `-dump-files` and `x.imp` depfile parsing on `fix/imp-depfile`.
- `@param [in]/[out]/[inout]/[own]/[drop]/[init]` maps to `-ownership`,
  `@[noescape]`, `@[returns_owned]`, `@[returns_borrowed]`, `@[must_use]`.
- `@require`/`@ensure` already exist as V's `requires`/`ensures` keyword
  clauses in `vlib/v/parser/contracts.v`, lowered to runtime assertions and
  preserved by `v verify` (`pref.preserve_fn_contracts`). What is still
  missing is C3's pinpoint parameter clauses with custom messages and
  `@return?` fault documentation.
- Static analysis relates to `-ownership`, `-autofree`, `v verify`,
  `-strict-arena`, `feat/null-pointer-safety` and `fix/null-pointer-safety`.
- The stdlib row covers `vlib/crypto/hkdf`, `vlib/uuid` (`new_v7`),
  `os.cache_dir()`/`data_dir()`/`config_dir()` for
  `path::{cache,config,data}_directory`, and `vlib/encoding/csv`; interfaces
  already cover C3's `any`.

Earlier idea-port rounds are `040-rust-ideas-port.md` (`cf5ed1a`),
`feat/rust-ideas-port` in `v-rust-ideas` (`@[optimize_*]`, `@[blocking]`,
unsafe global-asm rejection, `sync.SyncView`), and `v-hlang-ideas`
`feat/hlang-ideas` (`-strict-arena`, memory-model declarations, `vcert`,
`vmcp`, `@[nosuspend]`). Ideas also appeared in RFCs 001-014 and 036. No
C3-specific RFC existed before this one.

# Guide-level explanation

## Tier A: small, high-fit ports

### A1. Opt-in static-analysis pass (`-static-analysis`)

C3 0.8.8 `releasenotes.md` states that "Static analysis will flag 'maybe null'
pointers", with checks over loops, macros, slices and subscripts, simple
integer tracking, and simple escape analysis. C3 0.8.7 also introduced a
`--static-analysis=no` toggle for builds that need to opt out.

V should add a separate, opt-in static-analysis pass built on the fact
tracking already developed for `-ownership` and `fix/null-pointer-safety`.
It emits warnings by default under `-static-analysis`, with an explicit
`-static-analysis=no` kill switch. It does not change autofree insertions or
runtime behavior:

```v ignore
// v -static-analysis
fn sum(items []&int) int {
	total := 0
	for p in items {
		total += *p // warning: 'p' may be null (from 'items')
	}
	return total
}
```

Starting opt-in avoids false positives across existing `vlib` code, while the
kill switch gives CI and release scripts the same escape hatch C3 provides.

### A2. Pinpoint contract messages and fault documentation

V already has `requires`/`ensures`/`decreases`/`modifies` function contract
clauses (`vlib/v/parser/contracts.v`, `vlib/v/parser/frames.v`), lowered to
runtime assertions and preserved for `v verify` via
`pref.preserve_fn_contracts`. C3 adds two details V does not have: pinpoint
parameter clauses with a custom diagnostic
(`@require [a] a > 0 : "a must be greater than zero"`, issue #1804, 0.8.4),
runtime-checked macro postconditions (#2132, 0.8.8), and `@return?` fault
documentation (<c3-lang.org/language-common/contracts/>).

Extend V's existing clause syntax rather than adding a parallel attribute
family:

```v ignore
fn scale(a int) int requires a > 0 : 'a must be greater than zero' {
	return a * 2
}
```

The optional message is carried by the lowered assertion, so both runtime
checks and `v verify` diagnostics name the offending clause. A doc-only
`@[returns]` attribute can document the possible `!T`/`?T` results alongside
`@[must_use]`.

### A3. `$featdef` feature declarations

C3 0.8.7 introduced `$featdef: declaring features`, including declared
features (`$featdef WAYLAND;`), derived features
(`$featdef GFX_ENABLED = ...`), and a warning when code uses an undeclared
feature. V's `-d` flag combined with `$if flag ?` silently accepts typos in
feature names, which produces dead branches with no diagnostic.

```v ignore
$featdef WAYLAND
$featdef X11
$featdef GFX_ENABLED = WAYLAND || X11

fn main() {
	$if WAYLAND ? {
		init_wayland()
	}
}
```

Declaring a feature list lets the compiler validate `-d` flags and `$if`
feature names, and evaluates derived features at compile time.

### A4. Target-query builtins and generic instance cap

C3 issue #830 (0.8.8) added `$$POINTER_SIZE` and `$$VECTOR_SIZE` target
queries. V3 already parses `@`-prefixed compile-time pseudo variables
(`@OS`, `@BACKEND`, `@FILE`, `@VHASH`) in `parser.pseudo_variable_expr`, so
the idiomatic port is `@POINTER_SIZE` and `@VECTOR_SIZE` backed by
`pref.Target.pointer_bits`:

```v ignore
fn main() {
	$if @POINTER_SIZE == 64 ? {
		println('64-bit target')
	}
}
```

C3 0.8.7 also added `--max-generic-instances` (default 4096) to stop runaway
monomorphization. V should adopt `-max-generic-instances` with the same
default and a diagnostic naming the generic that exceeded the cap instead of
hanging or exhausting memory.

### A5. `-M <file>` live-source dependency map

C3 issue #1926 (commit `0b23d682`, 0.8.8) added `-M <file>` to write
Makefile-style dependency rules from live source analysis. V should emit
make/ninja-compatible rules from its import/module graph:

```v ignore
// v -M build/app.d
// build/app.d:
// build/app.o: src/main.v src/util.v vlib/os/os.v
```

This complements the existing `x.imp` depfile parsing on `fix/imp-depfile`
rather than replacing it, and gives external build systems a direct view of
V's module dependencies.

### A6. `@[interrupt]` handler attribute

C3 issue #253 (commit `9da7a98d`, 0.8.8) added `@[interrupt]` for x86/x64,
RISC-V and AVR targets. V should support the same attribute for bare and
freestanding targets:

```v ignore
@[interrupt(vector: 32)]
fn timer_isr() {
	ack_timer()
}
```

The compiler emits an interrupt-specific prologue/epilogue (including
saved-register handling where required) and rejects normal call conventions
or heap/autofree allocations inside the handler.

## Tier B: larger / defer

These are tracked as future work, not part of Tier A implementation:

- B1. Grouped generics `<.FOO>` (issue #3414, PR #3776,
  `--use-old-generics=yes`): touches V's generic parameter syntax and
  monomorphization; needs a dedicated RFC.
- B2. `std::io::Dir` `*at` handle (issue #3743): directory-relative fd/handle
  operations; depends on V's file/path abstraction work across platforms.
- B3. Native fuzzing `--sanitize=fuzzer` (issues #3505, #3506): requires
  sanitizer runtime integration across V's C and native backends.
- B4. Toolchain surface: `--compiler-rt-module`, `--split-modules`,
  `--function-sections`/`--data-sections`, `-gline-tables-only`,
  `--stack-probe`/`--stack-protector`, `--stats=<json>`, and `--lsp2`.
  Track as compiler CLI work; each flag needs backend coverage and tests.
- B5. Parser/semantics: `@local` (issue #3761), `@body` default parameters
  (issue #3718), multiline `@require` (issue #3636). Defer until A2 and
  attribute handling have settled.
- B6. Independent stdlib batch: `std::math::ease`, `std::math::linalg`,
  deflate compression levels / faster inflate, slicing-by-16 CRC32, and
  `List.resize`. These are library-only and can be ported independently of
  this RFC.

Issue links: `https://github.com/c3lang/c3c/issues/3414`,
`https://github.com/c3lang/c3c/issues/3743`,
`https://github.com/c3lang/c3c/issues/3505`,
`https://github.com/c3lang/c3c/issues/3506`,
`https://github.com/c3lang/c3c/issues/3761`,
`https://github.com/c3lang/c3c/issues/3718`,
`https://github.com/c3lang/c3c/issues/3636`.

# Reference-level explanation

- A1 runs as an opt-in checker pass after type checking and before code
  generation. It consumes nullability and escape facts produced by the
  `-ownership` / `fix/null-pointer-safety` analyses, tracks simple integer
  ranges and loop/slice/subscript bounds, and emits warnings without
  affecting autofree or generated code. `-static-analysis=no` disables it.
- A2 extends `parse_fn_contracts` and `lower_frame_checks` so a `requires` or
  `ensures` clause may carry `: 'message'` carried into the lowered assert.
  `@[returns]` is documentation only unless paired with `@[must_use]` or a
  contract mode.
- A3 adds a feature declaration table to the compiler session. `$featdef`
  entries declare and optionally derive features at compile time; `-d`
  flags and `$if <feature> ?` names are checked against that table, with a
  diagnostic for undeclared names. A transition mode should warn before
  becoming an error for existing projects.
- A4 reads target pointer/vector widths from `pref.Target` and exposes them
  as `@`-prefixed comptime pseudo variables. A counter in
  `transform/monomorphize.v` enforces `-max-generic-instances` (default
  4096) and aborts with the offending instantiation chain.
- A5 serializes the already-built import/module graph into make-style rules
  (with configurable output path and target name), written in a form both
  make and ninja can consume, alongside existing `x.imp` depfile parsing.
- A6 validates `@[interrupt]` on bare/freestanding targets only; the backend
  emits the target's interrupt return sequence and register save/restore,
  and the checker rejects allocations, suspend points and ordinary calls
  into non-interrupt code from the handler.

# Drawbacks

- New flags and attributes enlarge the compiler surface area; each Tier A
  item needs docs, tests and backend coverage.
- Static analysis may report false positives on unsafe pointer code; opt-in
  and a kill switch mitigate this but also limit immediate value.
- Strict `$featdef` checking can break projects that rely on arbitrary `-d`
  flags, so rollout needs a warning-only transition period.
- A default generic instance cap of 4096 could reject unusually large
  generated code; the cap must be configurable.
- `@[interrupt]` requires target-specific prologue/epilogue support and is
  meaningless on hosted targets.

# Rationale and alternatives

- Port ideas as V-native clauses, attributes and flags (`requires ... : 'msg'`,
  `-static-analysis`) rather than copying C3 syntax: V already uses keyword
  contracts, `@[...]` and single-dash flags.
- Keep static analysis opt-in rather than always on: matches C3's own
  `--static-analysis=no` escape hatch and avoids destabilizing existing
  `vlib` builds.
- Extend existing `-ownership` / `fix/null-pointer-safety` fact tracking
  rather than building a separate analysis framework from scratch.
- Defer Tier B instead of bundling it: grouped generics, sanitizers and
  stdlib expansions are independent efforts with their own review cycles.

# Prior art

- C3 0.8.8 unreleased notes:
  https://github.com/c3lang/c3c/blob/master/releasenotes.md
- C3 0.8.7 blog "$featdef: declaring features" and cleanup:
  https://c3-lang.org/blog/c3_0_8_7_a_big_heap_of_cleanup/
- C3 0.8.7 release: https://github.com/c3lang/c3c/releases/tag/v0.8.7
- C3 0.8.6 release: https://github.com/c3lang/c3c/releases/tag/v0.8.6
- C3 contracts documentation: https://c3-lang.org/language-common/contracts/
- C3 roadmap: https://c3-lang.org/getting-started/roadmap/
- C3 issues: `https://github.com/c3lang/c3c/issues/<n>` for #253, #830,
  #1804, #1926, #2132, #3289, #3634 and the Tier B numbers above.
- V prior art: `rfcs/040-rust-ideas-port.md`,
  `rfcs/002-function-contracts.md`, `rfcs/013-typed-custom-attributes.md`,
  `doc/ownership.md`, `doc/nosuspend.md`.

# Unresolved questions

- Should `-static-analysis` eventually be enabled by default, and which
  diagnostics should be errors rather than warnings?
- What exact syntax should `requires`/`ensures` take for messages and macro
  bodies, and which modes enable their runtime checks?
- How should existing `-d` flags migrate to `$featdef` without breaking
  downstream build scripts?
- Should `@POINTER_SIZE` report bits (matching `pref.Target.pointer_bits`) or
  bytes (matching C3's `$$POINTER_SIZE`)?
- Which freestanding targets should `@[interrupt]` support first, and how
  should ISR-safe calls be annotated?

# Acceptance criteria

- Each Tier A item has a tracking V issue and an implementation PR with
  positive and negative compiler or library tests.
- `-static-analysis` is opt-in, `-static-analysis=no` disables it, and its
  default run produces no new failures on `vlib`.
- `requires`/`ensures` accept an optional `: 'message'` clause, evaluate
  constant conditions at compile time, and report the supplied message on
  runtime failures.
- `$featdef` supports declared and derived features and warns on undeclared
  feature use, with a documented migration path for existing `-d` users.
- `-max-generic-instances` stops runaway monomorphization with an actionable
  diagnostic, and target queries return correct values per target.
- `-M <file>` produces dependency rules usable by make and ninja, and
  `@[interrupt]` emits correct prologue/epilogue on at least one bare target.
- Every implemented item is documented in V's help and docs alongside the
  corresponding RFC 040-style prior-art entry.

# Future possibilities

- Promote stable Tier A static-analysis checks into default `-autofree` or
  `-ownership` diagnostics once `vlib` is clean.
- Add fault-effect summaries based on `@[returns]` to `vls` and `v verify`.
- Extend C3-style target queries to ABI, alignment and SIMD feature probes.
- Revisit Tier B grouped generics and `--sanitize=fuzzer` once generic
  instantiation and sanitizer runtimes have their own designs.
