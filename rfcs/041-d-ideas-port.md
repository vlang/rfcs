- Topic Name: d_ideas_port
- Start Date: 2026-12-25
- RFC PR: [vlang/rfcs#00000](https://github.com/vlang/rfcs/pull/00000)
- V Issue: [vlang/v#00000](https://github.com/vlang/v/issues/00000)

# Summary

Survey recent D programming language, DIP, and DMD ideas (as of 2026-12-25)
and map the ones that fit V's existing design to concrete V compiler
changes. Each idea is scoped, tied to its upstream D source, and marked as
implemented, proposed, or deferred.

This RFC is a port map, not a commitment to adopt D semantics verbatim.
V intentionally keeps its own syntax, `@[...]` attribute contracts, and
opt-in analysis modes.

# Motivation

D's DIP process, release changelogs, and DMD master produce concrete, small
compiler features: `@mustuse` on types, C-compatible bitfields with defaults,
a deliberately conservative data-flow analysis, coverage for inlined calls,
and compile-time-only functions. Re-reading them against V's existing
`-ownership`, `-autofree`, `v verify`, `-checked-unsafe`, `-strict-arena`,
`$comptime`, and `@[params]` avoids reinventing designs and highlights a few
small, high-value additions.

It also prevents duplicate work: several D ideas are already present in V
under different names, and others depend on D's qualifier lattice or edition
machinery that V does not have.

Previous idea-port rounds in this series are
`rfcs/040-rust-ideas-port.md` (Tier A implemented on branch
`feat/rust-ideas-port`, PR vlang/v#36116) and `feat/hlang-ideas`
(PR vlang/v#36085). This RFC uses the same tiered port-map format.

Also surveyed without a proposed V port: DMD 2.113's
`with(auto x = expression())`, static array length inference,
`pragma(printf)` calls allowed in `@safe`, coverage and `-ftime-trace`
plumbing, DMD 2.114's CodeView/PDB improvements, UCRT on Windows,
`dub generate ninja`, `GCHeapMallocator`, language-dependent casing in
`std.uni`, and dlang/dmd master's CTFE AA literal folding, `-H` header
generation fixes, and `pragma(printf)` surplus-argument checks. These are
toolchain or library changes with no matching V gap.

# Already covered in V ("previous")

| D idea | V counterpart | Status |
| --- | --- | --- |
| `1NNN-RAC2` `__sumtype` / `.match`, DIP1048 | Sum types, exhaustive `match` | Implemented (B5) |
| DMD 2.114 `@__ctfe` | `$comptime` / `@[comptime]` | Partial |
| DIP1053 tuple unpacking | `a, b := f()` multi-assign | Implemented |
| DIP1030 named arguments | `@[params]` trailing struct | Partial (B4) |
| DIP1038 `@mustuse` | `@[must_use]` on fns/methods | Partial (A1) |
| DIP1051 bitfields | `bitfield` module, `[flag]` enums | Partial (A2) |
| DIP1021/DIP1035, fast DFA escape/null | `-ownership`, `-autofree`, `v verify` | Implemented / A3 |
| `1NNN-RAC` `@async` / `await` | V coroutines | Partial |

Details: only by-ref match-arm borrow analysis from `1NNN-RAC2` is new to V;
DIP1030 covers `f(x, name: 'a')` but not arbitrary reordering or default
params; `@[must_use]` is a warning in
`vlib/v/types/checker_tail_stmt.v:766`, while D applies `@mustuse` to
struct/union types as an error; `bitfield` and `[flag]` enum bitfields are
partial counterparts to DIP1051, and
`doc/c_and_v_type_interoperability.md:201` states that C struct bitfields
have no V type; `-checked-unsafe` and `-strict-arena` complete the coverage
of D's ownership and escape analysis. `@[comptime]` enables compile-time
evaluation and prunes unused runtime code, but intentionally still allows
runtime calls (`vlib/v/skills/v-lang/meta_reference_test.v:115`), so D's
`@__ctfe` runtime-call rejection is only partial and a separate
`@[comptime_only]` attribute is not proposed.

# Guide-level explanation

## Tier A: small, high-fit ports

### A1. `@[must_use]` on types and discarded struct-rvalue assignments

Based on DIP1038 (2.099.1 partial) and DMD 2.114's diagnostic that forbids
discarding an assignment to a struct rvalue. V already warns when a
`@[must_use]` function or method result is discarded
(`vlib/v/types/checker_tail_stmt.v:766`). Extend `@[must_use]` to type
annotations so any discarded expression statement of that type warns by
default, and becomes an error under `-ownership` or `-strict-arena`.

```v ignore
@[must_use]
struct LockGuard {
	mu &Mutex
}

fn acquire(mu &Mutex) LockGuard {
	return LockGuard{mu}
}

fn f(mu &Mutex) {
	_ = acquire(mu) // explicit discard stays allowed
	acquire(mu) // warning: @[must_use] value discarded
}
```

The sibling diagnostic for assignments whose left-hand side is a struct
rvalue can reuse the same checker path.

### A2. C-compatible struct bitfields with defaults and range checks

Based on DIP1051 (2.101.2 preview) and DMD 2.113's default values in
C-style bitfields (in D, `int a : 4 = 2`) with compile-time range checking.
Add a `field : N = default` bit-width suffix on integer struct fields, with
compile-time width and default-fit checks, C backend emission, and an
`__traits(isOverlapped, field)`-style comptime trait for overlapping bit
storage. This closes the gap recorded in
`doc/c_and_v_type_interoperability.md:201`.

```v ignore
struct Header {
	version u8 : 4 = 2 // 2 fits in 4 bits
	flags u8 : 3 = 0
	mode u8 : 1 = 0
}
```

### A3. Cheap opt-in fast DFA lint

Based on DMD 2.113's `-preview=fastdfa` (variable-centric nullability and
truthiness analysis that gives up on complex variables to avoid false
positives, plus uninitialized-read reports) and DMD 2.114's cell-based fast
DFA escape analysis. Add an opt-in `-fastdfa` flag for a cheap lint that
reports definite uninitialized local reads, definite `none` optional
unwraps, and definite null pointer dereferences:

```v ignore
fn f(p &User, maybe ?User) {
	if isnil(p) {
		println(*p) // opt-in warning: definite null dereference
	}
	if maybe == none {
		println(maybe?) // opt-in warning: definite none dereference
	}
}
```

The analysis deliberately gives up on loops, `match`, closures, address-taken
locals, and non-straight-line statements instead of emitting false positives.
It complements `v verify` and `-ownership`; warnings escalate to errors with
`-W`. Because V3 surface syntax requires local initializers, the
uninitialized-read case is mainly reachable through compiler-internal ASTs,
while definite `none`/null derefs are directly reachable from V source.

### A4. Coverage counters for inlined calls and compiler timing sub-phases

Based on DMD 2.113's `-cov` counters for inlined functions, inlining in a
separate pass, and `-ftime-trace` template instance detail, plus DMD 2.114's
inliner and template sub-phase spans. V's C backend already emits coverage
counters inside function bodies and C-toolchain inlining preserves those
side effects, so `-cov` already counts inlined `@[inline]` functions. The
remaining gap is compiler timing visibility: `-show-timings` / `-v` should
expose inliner and template sub-phase spans:

```v ignore
@[inline]
fn inc(x int) int {
	return x + 1 // -cov counts calls inlined at call sites too
}
```

## Tier B: larger ports

### B1. DIP1052 editions

Accepted in D, with the DIP in review in `dlang/DIPs`. A language-version
opt-in lets code select a newer semantics set without breaking older source.
This has a similar surface to V's `-d` compatibility flags and needs a
policy for `vlib`, `v fmt`, and tool commands before any implementation.

### B2. DIP1049 Primary Type Syntax

In review in `dlang/DIPs`. A canonical, round-trippable type syntax would
let V print types in diagnostics and `$comptime` code that parse back to
the same type. Attractive for error messages and generic trait output, but
touches the parser and type printer across the whole compiler.

### B3. DIP1054 Uncallable delegates

In review in `dlang/DIPs`. D allows converting a callable delegate to an
uncallable one as part of its qualifier-conversion lattice. Deferred: V
does not have D's qualifier lattice, so the port does not map cleanly onto
`&`, `mut`, and method receivers.

### B4. Full named arguments, default parameters, and IFTI

Based on DIP1030 (2.103.1 partial) and DMD 2.114's improved IFTI with named
arguments. V's `@[params]` trailing struct covers `f(x, name: 'a')`, but not
arbitrary argument reordering or default parameter values. Both require a
larger parser and signature-matching change and are deferred.

### B5. By-ref match-arm borrow checks

From `DIPs/1NNN-RAC2.md` ("Sum Type by Struct", merged PR #261 on
2026-09-24). D lowers `__sumtype` + `.match` to ternary chains, which V's
sum types and exhaustive `match` already cover. The one genuinely new piece
is by-reference match-arm borrow checking: ensuring a borrowed reference
captured by one arm cannot outlive the matched value.

### B6. Comptime `needs_destruction` trait

Based on DMD 2.113's `__traits(needsDestruction, T)`. V's destruction
predicate is split across `vlib/v/types/checker_ownership_d_ownership.v`
(real check, only in `-d ownership` builds),
`vlib/v/types/checker_ownership_notd_ownership.v` (stub returning `false`),
and `vlib/v/gen/c/stmt.v` (codegen-side predicate). Surfacing a truthful
comptime trait requires unifying these paths and adding parser/checker/eval
plumbing; deferred until the ownership and standard V3 paths share one
predicate.

# Reference-level explanation

- A1 extends `@[must_use]` validation from function/method declarations to
  type declarations, and extends the expression-statement checker in
  `vlib/v/types/checker_tail_stmt.v` to consult the statement's type.
  Explicit `_ = expr` remains an opt-out. The error severity under
  `-ownership` / `-strict-arena` reuses existing ownership diagnostic
  severity handling. The companion check rejects assignments to struct
  rvalues at the same site.
- A2 adds a bit-width field flag to the struct field AST and a parser rule
  for `: N` plus an optional `= default` constant expression. The checker
  validates `N > 0`, integer field type, and that `default` fits in `N`
  bits at compile time. The C backend emits a native C bitfield for C ABI
  compatibility; non-C backends use a packed storage word. A comptime
  predicate modeled on `__traits(isOverlapped, field)` reports whether two
  fields share a storage unit.
- A3 runs a separate opt-in, intraprocedural pass over a simplified CFG.
  State is tracked per variable; on complex control flow, aliasing, or
  unsupported expressions the pass stops analyzing that variable instead
  of reporting a diagnostic. A future extension can follow DMD 2.114's
  cell-based escape analysis, allowing values reached through indirection
  and treating the first 29 parameters as potential outputs.
- A4 adds timed spans for the inliner and template instantiation phases to
  the existing timing output. V's C backend already emits coverage counters
  inside function bodies, and C-toolchain inlining preserves those side
  effects, so `-cov` already counts inlined `@[inline]` functions; the port
  documents and regression-tests that behavior rather than adding synthetic
  counters.
- Tier B items require dedicated RFCs before implementation; B5 builds on
  `-ownership` borrow tracking at `match` arm boundaries.

# Drawbacks

- Attribute and flag proliferation: V already has many `@[...]` attributes
  and `-d` / `-ownership` switches. Mitigated by reusing existing attribute
  parsing and diagnostic severity paths.
- C bitfield layout (allocation unit and packing order) varies across C
  ABIs and targets; matching the target ABI adds backend complexity.
- A3 can miss real bugs by design when it gives up on complex variables,
  and its opt-in flag adds another analysis mode to document and test.
- Tier B items touch the core parser, type printer, and ownership model;
  shipping them prematurely would risk regressions across `vlib`.

# Rationale and alternatives

- Copy D syntax verbatim (`@mustuse`, `int a : 4 = 2`, `@__ctfe`):
  rejected; V uses `@[...]` attributes and its own field declaration order.
- Adding `@[comptime_only]` to reject runtime calls of `@[comptime]`
  functions: rejected; V's `@[comptime]` intentionally permits runtime
  calls (asserted by `vlib/v/skills/v-lang/meta_reference_test.v:115`), and
  pruning already omits object code when used only at compile time.
- Full data-flow or borrow analysis instead of A3's conservative lint:
  rejected for v1 because `v verify` and `-ownership` already cover the
  sound end of the spectrum, while A3 targets obvious mistakes at low cost
  and with minimal false positives.
- DIP1052 editions versus extending V's `-d` flags: start from `-d` flags
  so existing compatibility machinery is reused; a full edition system is
  only justified if breaking language changes accumulate.
- Full named arguments versus extending `@[params]`: extending the
  trailing-struct convention keeps the parser simple and avoids D-style
  signature overloading.
- Porting DIP1046 `ref` variable declarations (`2.111.0`): not proposed;
  V's explicit `&` and `mut` parameters already occupy this design space.

# Prior art

- `dlang/DIPs` `DIPs/README.md`:
  https://github.com/dlang/DIPs/blob/master/DIPs/README.md (in review:
  DIP1048, DIP1049, DIP1054; accepted: DIP1030 2.103.1 partial,
  DIP1038 2.099.1 partial, DIP1046 2.111.0, DIP1051 2.101.2 preview,
  DIP1052, DIP1053).
- DIP pages: https://github.com/dlang/DIPs/blob/master/DIPs/DIP1030.md ,
  `DIP1038.md`, `DIP1046.md`, `DIP1048.md`, `DIP1049.md`, `DIP1051.md`,
  `DIP1052.md`, `DIP1053.md`, `DIP1054.md`.
- `DIPs/1NNN-RAC2.md` ("Sum Type by Struct", PR #261, 2026-09-24):
  https://github.com/dlang/DIPs/blob/master/DIPs/1NNN-RAC2.md
- `DIPs/1NNN-RAC.md` ("Stackless Coroutines", 2025):
  https://github.com/dlang/DIPs/blob/master/DIPs/1NNN-RAC.md
- DMD 2.113.0 changelog (2026-08-17):
  https://dlang.org/changelog/2.113.0.html
- DMD 2.114.0 changelog (2026-11-01):
  https://dlang.org/changelog/2.114.0.html
- `dlang/dmd` master through 2026-12-25: https://github.com/dlang/dmd
- V prior art: `rfcs/040-rust-ideas-port.md`,
  `rfcs/005-ffi-memory-lifetime-contracts.md`,
  `rfcs/008-sendable-types.md`, `rfcs/013-typed-custom-attributes.md`,
  `doc/ownership.md`, `doc/c_and_v_type_interoperability.md`,
  `comptime.md`, `vlib/v/types/checker_tail_stmt.v:766`.

# Unresolved questions

- Should `@[must_use]` on types warn by default or only under
  `-ownership` / `-strict-arena`?
- Which C bitfield allocation-unit and packing rules should the C backend
  target for each platform?
- Should A3's fast DFA lint be enabled by `-ownership`, `-strict-arena`,
  or a standalone flag?
- How should DIP1052-style editions interact with existing `-d` flags and
  unmodified `vlib` sources?

# Future possibilities

- Revisit DIP1046 `ref` variable declarations and a broader family of
  comptime type traits modeled on D's `__traits`.
- Full `@async` / `await` state-machine transformation from `1NNN-RAC`
  on top of V coroutines.
- DMD 2.113's `with(auto x = expression())` scoped bindings and static
  array length inference.
- D's CTFE AA literal optimizations (avoiding lowering when no code is
  generated and folding constant-key literals) for V's `$comptime`
  evaluator.
- Richer compiler timing exports (for example `-ftime-trace`-style JSON)
  if V adds build diagnostics tooling.
