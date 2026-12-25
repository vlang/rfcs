- Topic Name: rust_ideas_port
- Start Date: 2026-12-25
- RFC PR: [vlang/rfcs#00000](https://github.com/vlang/rfcs/pull/00000)
- V Issue: [vlang/v#00000](https://github.com/vlang/v/issues/00000)

# Summary

Survey recent Rust language, compiler and standard-library ideas (as of
2026-12-25) and map the ones that fit V's existing design to concrete V
compiler changes. Each idea is scoped, tied to its upstream Rust source, and
marked as implemented, proposed, or deferred.

This RFC is a port map, not a commitment to adopt Rust's semantics verbatim.
V intentionally keeps its own syntax, autofree model, and opt-in analysis
modes.

# Motivation

Rust's public design process produces well-specified, battle-tested proposals
for ownership, unsafe boundaries, compile-time evaluation, attribute
contracts, and concurrency. Re-reading them when V already has `-ownership`,
`-checked-unsafe`, `v verify`, `$comptime`, `@[noalloc]`, and `@[nosuspend]`
avoids reinventing designs and highlights small, high-value additions.

It also prevents duplicate work: several Rust ideas are already present in V
under different names, and others depend on features V does not have.

# Already covered in V ("previous")

| Rust idea | V counterpart | Status |
| --- | --- | --- |
| Ownership, moves, borrows, `'a`, `Drop`, `Arc` | `-ownership`, `Owned`/`Copy`/`Drop`, `sync.arc` | Implemented |
| Miri / UB checks in unsafe code | `-checked-unsafe`, `v verify`, `-strict-arena` | Implemented / RFC 041 |
| `Send`/`Sync` transfer checks | `@[send]`, `@[sync]`, `@[no_send]`, `@[no_sync]` in `-ownership`; `@[sendable]` in RFC 008 was an earlier name | Implemented |
| `const fn` / comptime | `$comptime` (`comptime.md`) | Implemented |
| Blocking call lint | `@[nosuspend]` (`doc/nosuspend.md`) | Implemented |
| Inline asm soundness | `-checked-unsafe` inline asm rejection | Implemented |

# Guide-level explanation

## Tier A: small, high-fit ports

### A1. Per-function optimization hints

Rust 1.101.0 stabilized `#[optimize(size)]`, `#[optimize(speed)]`, and
`#[optimize(none)]`. V gets the same opt-in hints as function attributes:

```v
@[optimize_size]
fn cold_path() {
	// compiled for code size when optimizations are enabled
}

@[optimize_speed]
fn hot_loop() {
	// compiled for speed when optimizations are enabled
}

@[optimize_none]
fn debug_only() {
	// avoids most optimizations for easier debugging
}
```

Hints are advisory, affect optimized builds only (not `-g` / `-O0`), and do
not change observable semantics. They complement `@[direct_array_access]`
and fit V's attribute contract family.

### A2. `@[blocking]` diagnostic marker

Based on [rust-lang/rfcs#3639](https://github.com/rust-lang/rfcs/pull/3639).
`@[blocking]` marks a function or `C` declaration as performing a blocking
operation. `@[nosuspend]` then diagnoses calls to it even when the callee's
body is unavailable or the callee is a foreign function:

```v
@[blocking]
fn wait_for_external_event() {}

@[nosuspend]
fn must_not_block() {
	wait_for_external_event() // error: blocking call inside @[nosuspend]
}
```

This generalizes `@[nosuspend]`'s hardcoded list of known blocking calls
without making the check unsound.

### A3. `unsafe` global/global asm boundary

Based on [rust-lang/rfcs#4014](https://github.com/rust-lang/rfcs/pull/4014).
Under `-checked-unsafe`, V rejects inline assembly in user code because it
can overwrite symbols and violate the checked boundary. Extending the same
rule to file-scope/global asm constructs closes the remaining hole.

### A4. `SyncView` compile-time sharing wrapper

Stabilized in Rust 1.101.0 (`std::sync::SyncView`). A wrapper that lets a
struct be shared across threads while gating access to its non-sendable inner
value behind a compile-time uniqueness proof:

```v ignore
import sync

struct Inbox {
	name string
	inner sync.SyncView[Receiver]
}

fn (inbox &Inbox) name_only() string {
	return inbox.name // safe to share
}

fn (mut inbox Inbox) recv() ?int {
	return inbox.inner.as_mut().recv()
}
```

No mutex or atomic is added; ownership checking enforces exclusive access
at `as_mut()`. Complements `@[sync]` / `@[no_sync]` rather than replacing them.

## Tier B: larger ports

### B1. Owning references (`&own T`)

Based on [rust-lang/rfcs#4000](https://github.com/rust-lang/rfcs/pull/4000).
Allocation-agnostic owned indirection: moves ownership of the pointee without
copying the value, supports partial moves, and drops the pointee on scope
exit. Relates directly to `^T` managed pointers
([vlang/rfcs#23](https://github.com/vlang/rfcs/pull/23)) and V's `Owned` /
`Drop` ownership markers. Needs design work on stack, array-element and heap
backings before implementation.

### B2. `freeze` semantics for uninitialized memory

Based on [rust-lang/rfcs#4001](https://github.com/rust-lang/rfcs/pull/4001),
mirroring LLVM's `freeze`. Would give `v verify` and `-checked-unsafe` an
explicit operation that turns indeterminate bytes into an arbitrary but
defined value, making future UB reasoning sound. Deferred until checked
unsafe models provenance/uninit explicitly.

### B3. `const` interface methods

Based on [rust-lang/rfcs#4008](https://github.com/rust-lang/rfcs/pull/4008).
Allows interface methods to be called inside `$comptime` functions, with a
`const`-qualified interface contract. Builds on V's existing `$comptime`
support.

### B4. `f16b` (bfloat16) element type

Based on [rust-lang/rfcs#3983](https://github.com/rust-lang/rfcs/pull/3983),
merged in Rust 1.101.0. Adds a 16-bit brain-float storage type for FFI,
SIMD, and matrix APIs (no scalar arithmetic required in v1). Relevant to
`vls-simd` and native backends.

### B5. Explicit tail calls (`become`)

Based on [rust-lang/rfcs#3407](https://github.com/rust-lang/rfcs/pull/3407).
A guaranteed tail-call elimination keyword that fails compilation if the
backend cannot reuse the frame. Requires C backend lowering to a jump/trampoline
and is therefore deferred.

### B6. Borrow-checker / trait-solver / front-end parallelism ideas

Polonius alpha, the next-generation trait solver, and the parallel front-end
(Rust blog, Aug-Nov 2026) are implementation strategies rather than language
features. Track for V's `-ownership` and `vlib/v/` performance work; no
dedicated V RFC yet.

# Reference-level explanation

- A1 is recognized as a function attribute in the parser, validated by the
  checker, and lowered to backend-specific optimization hints where the C
  compiler or native backend supports them. Unsupported backends ignore the
  hint with no diagnostic, matching Rust's "hint, not guarantee" contract.
- A2 extends the `@[nosuspend]` reachable-call analysis: a callee carrying
  `@[blocking]` is treated as a suspension point immediately, without
  expanding its body. On `C` declarations `@[blocking]` is a trusted foreign
  contract, matching the existing `@[nosuspend]` foreign contract model.
- A3 extends the existing `-checked-unsafe` asm guard to global asm forms.
- A4 is a library type plus ownership-checker support for uniqueness-gated
  access; the runtime representation is a single inner value with no wrapper
  indirection at optimized builds.

# Drawbacks

- Attribute proliferation: V already has several function attributes, and
  each new one increases surface area. Mitigated by reusing existing
  attribute parsing and validation paths.
- `@[blocking]` is a trusted annotation, so a wrong annotation weakens the
  `@[nosuspend]` guarantee in the same way a wrong `@[nosuspend]` on a `C`
  declaration does.
- Tier B items interact with the core type system and ownership model;
  shipping them prematurely would risk regressions across `vlib`.

# Rationale and alternatives

- Copy Rust syntax verbatim (`#[optimize(...)]`): rejected; V uses `@[...]`
  attributes.
- Implement blocking detection purely by body analysis (current
  `@[nosuspend]`): insufficient for foreign or opaque callees, which is why
  an explicit `@[blocking]` marker is useful.
- Add `&own T` immediately: rejected for now because V's `^T` managed pointer
  RFC already occupies part of this design space; both should be designed
  together.

# Prior art

- Rust 1.101.0 release notes: `#[optimize(...)]`, `std::sync::SyncView`,
  Cargo `trim-paths` and configurable build profiles.
- rust-lang/rfcs#4000 (owning references), #4001 (`freeze`), #3407 (explicit
  tail calls), #3573 (`is` operator - not ported, V already has `is`),
  #3639 (`#[diagnostic::blocking]`), #3983 (`f16b`), #4008 (`const` trait
  methods), #4014 (`unsafe global_asm`), #4019/#4020 (strict `Future` and
  `poll_progress` - only relevant if V's async model changes).
- V prior art: `rfcs/001-managed-ptr-type.md`, `rfcs/005-ffi-memory-lifetime-contracts.md`,
  `rfcs/008-sendable-types.md`, `rfcs/041-checked-unsafe.md`,
  `doc/ownership.md`, `doc/nosuspend.md`, `comptime.md`.

# Unresolved questions

- Should `@[optimize_*]` be exposed through `-O` profiles as well as
  attributes?
- Should `@[blocking]` be checked transitively from coroutine entry points
  beyond `@[nosuspend]`?
- How should `&own T` and `^T` managed pointers share ownership and drop
  rules?

# Future possibilities

- Compiler-supported `-trim-paths` for reproducible V binaries.
- Polonius-style location-sensitive borrow analysis for `-ownership`.
- `freeze`-aware models in `v verify` once uninitialized memory is modeled
  explicitly.
