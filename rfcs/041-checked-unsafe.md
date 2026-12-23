- Topic Name: `checked_unsafe`
- Start Date: 2026-12-15
- RFC PR: [vlang/rfcs#41](https://github.com/vlang/rfcs/pull/41)
- V Issue: [vlang/v#34304](https://github.com/vlang/v/issues/34304)

# Summary

Add an opt-in *checked unsafe* mode to V, enabled with `-checked-unsafe`
(`-d checked_unsafe` for conditional code), plus a checked allocator for manual
memory management. In that mode, every operation that V already requires to be
wrapped in `unsafe {}`, or that goes through an `[unsafe]` API or `C.` FFI, is
either performed safely or ends in a deterministic V panic. It never silently
corrupts memory, and it stays fully compatible with V's existing safe code.

The checked allocator gives `-gc none` programs deterministic use-after-free,
double-free and invalid-free detection, and it is the substrate for bounds checks
in unsafe pointer code. The design borrows the *guarantee* shape of Fil-C's GIMSO
semantics ("garbage in, memory safety out") but applies it only at V's unsafe
boundary, rather than to an entire C program.

# Motivation

V's safe subset is memory safe: array and string accesses are bounds checked, nil
references need `unsafe { nil }`, and the default garbage collector reclaims
memory. The checked language ends at an explicit boundary:

1. `unsafe {}` blocks and `[unsafe]` functions: pointer arithmetic, pointer
   indexing, union field punning, incompatible casts, manual `free`.
2. `C.` interop declarations in `.c.v` files, where the C side is trusted.
3. Manual memory management with `-gc none` (and `-autofree` / `[manualfree]`),
   which is a supported deployment mode for long-running servers that want
   predictable latency and no GC pauses.

Everything past that boundary is exactly as unsafe as C. That is a deliberate
and reasonable design, but it means a single mistake in a hundred lines of
`unsafe` can corrupt a long-running process, and there is currently no way to
ask the compiler to check that boundary at runtime. Today's mitigations are
partial:

- `-cflags -fsanitize=address` (ASan) is possible, but it is an external,
  toolchain-specific add-on. It cannot use V's own knowledge of an array's
  length or a string's capacity, and it misses the "out of bounds of A but
  inside a live B" class of bugs, because it validates the final address
  rather than the pointer's provenance.
- `-ownership` is a compile-time check for a subset of owned values. It is
  optional and does not model raw pointers or C memory.
- `-race` finds data races, not out-of-bounds or use-after-free.
- The default Boehm GC prevents most use-after-free, but only while the object
  is still reachable; `-gc none` has no such protection.

The expected outcome is a mode that a developer can enable in tests, fuzzing
and (with measured overhead) in server builds, where a memory bug becomes a
readable panic naming the pointer, its bounds and the V line, instead of a
silent corruption.

# Guide-level explanation

You do not have to change your program to use it:

```sh
v -checked-unsafe -gc none run server.v
v -checked-unsafe test .
```

In checked unsafe mode, V installs guards at three places.

1. **Allocations and frees.** Every block obtained from V's `malloc` family is
   tracked. `free` validates that the pointer is the base of a live block. A
   double free, a free of an interior pointer, a free of a stack or foreign
   pointer, or a use of a block after it was freed is a panic. Freed blocks are
   poisoned and quarantined, so the panic is deterministic even if the program
   would otherwise have reused the memory.

2. **Unsafe pointer accesses.** Inside `unsafe`, `p[i]`, `*p`, `p.field` and
   pointer arithmetic are checked against the bounds of the object `p` belongs
   to, when V or the allocator knows them. Where V knows more (a `[]T`'s length,
   a `string`'s byte length, a fixed array's size) the check uses that bound
   directly.

3. **Diagnostics.** A failure looks like a normal V panic with extra detail:

```
==================
checked-unsafe: out of bounds write
  pointer:     0x7f3a2c001028  [0x7f3a2c001000, 0x7f3a2c001040)
  access:      8 bytes at 0x7f3a2c001028
  object:      64 bytes, live, allocated at server.v:42
  access site: server.v:117
==================
```

Normal safe code is unaffected: it is still checked by the compiler and by the
existing runtime checks, and the checked-unsafe machinery is compiled out when
the flag is absent. The mode is a debugging and hardening tool, not a sandbox:
it makes buggy unsafe code fail loudly, it does not make hostile code safe to
run. In particular, memory that came from C libraries is opaque unless the whole
stack is built with checked semantics, exactly as Fil-C requires a fully
recompiled userland.

# Reference-level explanation

## 1. CLI surface

- New compiler flag `-checked-unsafe`, parsed in `cmd/v/v.v` and `vlib/v/pref`.
  It sets `pref.Preferences.checked_unsafe` and defines the target-visible
  custom option `checked_unsafe` (so `$if checked_unsafe ? {}` and
  `*_d_checked_unsafe.v` files work, like `-d ownership` does).
- Off by default. Allowed with the C backend in the first implementation;
  other backends (`fastc`, native, wasm) may ignore it with a clear diagnostic
  until they grow the same hooks.
- `-checked-unsafe` implies `-d checked_unsafe`; plain `-d checked_unsafe` also
  enables the runtime pieces but not future compiler-side policy changes.
- Recommended combinations: `-gc none` (full value), default GC (access checks
  only; `free` checks are skipped because the GC owns reclamation), and
  `-autofree` (allocator checks).
- Not compatible with `-prealloc` in v1 (the arena owns memory in bulk); the
  compiler rejects the combination with a clear message.

## 2. Checked allocator (manual memory)

Implemented in a new `vlib/builtin/checked_unsafe_d_checked_unsafe.c.v`, with
small `$if checked_unsafe ?` hooks in `vlib/builtin/allocation.c.v`'s
`malloc`, `vcalloc`, `v_realloc` and `free`.

### Layout

Every allocation is prefixed with a 32-byte header, keeping the payload
16-byte aligned (the minimum alignment of the existing allocators):

```
struct CheckedAllocHeader {
    magic   u64   // live or freed magic
    lower   u64   // payload address
    upper   u64   // payload end
    origin  u64   // packed file id + line of the allocation site
    size    u32
    state   u32   // live / freed / quarantined
}
```

The header is *not* part of the capability: the reported bounds are
`[lower, upper)`, and the header itself can never be addressed through a
checked pointer because checks reject accesses below `lower`.

### Allocation

`malloc(n)` under checked mode reserves `n + sizeof(header)`, fills the header,
zero-initialises or poisons the payload according to the existing
`debug_malloc` behaviour, registers the block in the live table, and returns
`lower`. `vcalloc` keeps its zeroing contract. `v_realloc` validates the old
header first (so it panics on a freed or invalid pointer, unlike libc
`realloc`), then resizes while preserving the live registration.

### Free

`free(p)` under checked mode:

1. Returns for `null`, for the existing `none__` / `error_sentinel` singletons,
   and for arena-owned or untracked blocks, exactly like the current code.
2. Rejects pointers without a valid header (`free` of a stack address, of an
   interior pointer, of C memory not allocated by V).
3. Rejects a block whose state is not live: this is the double-free check.
4. Poisons the payload (`0xFD`), sets the state to freed, clamps
   `upper = lower`, and moves the header to a bounded quarantine ring
   (default 1024 blocks / 16 MiB, tunable with
   `-d checked_unsafe_quarantine_kb=N`).
5. Only when the quarantine is full does it return the oldest block to the
   platform allocator (`free` / `_aligned_free`).

The quarantine is what makes the guarantee deterministic: the memory is not
reused while a stale pointer could still reach it. This mirrors Fil-C's free
singleton idea with much less machinery.

The live table is a page-indexed open-addressed hash map from page number to a
list of headers (ASan uses a shadow address space for the same purpose; a hash
map avoids reserving terabytes and works on 32-bit and Windows). It is
protected by a mutex in v1; allocation from a checked build is a debug-grade
cost, not a production hot path assumption.

### Thread safety

All header and table updates use the mutex or atomics. A racing access on a
non-atomic pointer is still a data race; checked mode must not *add* unsafety in
that case. The checks are conservative: a torn pointer can fail a check
(panic), never pass one it should not.

## 3. Access checks in the C backend

`vlib/v/gen/c` already tracks `g.unsafe_depth` (incremented for `unsafe`
blocks, `[unsafe]` function bodies and unsafe expressions). The checked mode adds
a generator flag `g.checked_unsafe` and, when `unsafe_depth > 0`, rewrites:

| V expression | Emitted check |
| --- | --- |
| `p[i]` on `&T` | `checked_index(p, i, sizeof(T))` |
| `*p` | `checked_deref(p, sizeof(T))` |
| `p.field` on `&Struct` | `checked_deref(&p.field, sizeof(field))` |
| `p + n`, `p - n` | `checked_ptr_add(p, n * sizeof(T))` (result may point one past the end; dereference checks again) |
| `&a[i]`, `a.data[i]`, `s.str[i]` in unsafe | same call, but with compile-time-known `[lower, upper)` from the aggregate, no table lookup |

Each check is overflow-safe, in the style Fil-C documents: after proving
`ptr >= lower`, test `ptr <= upper - size` (or `ptr < upper && ptr + size <= upper`
when `size` is not statically bounded by an aligned access). Checks are performed
against `p`'s own object, not against the final address, so the classic
"out of bounds of A but inside B" bug (`x[y - x]`) is caught: the offset is
validated against `x`'s capability.

Fast paths, in order:

1. `p` derived from a V aggregate with known length/capacity: compare against
   `base` and `base + len` directly (no table lookup). This is the common case
   in stdlib unsafe code and is the reason V can be cheaper than a
   C-wide checker.
2. `p` is null: panic with a clear message.
3. `p` is in the live table: use its header bounds.
4. `p` is in a freed/quarantined block: panic (use after free).
5. `p` is unknown (C memory, stack, foreign): in v1 the check is skipped with
   an optional `-d checked_unsafe_warn_external` warning. Full coverage
   requires the C boundary to participate (see future possibilities).

Because the checks only run inside `unsafe`, and the table lookup only happens
when static bounds are unavailable, the expected cost for normal programs is
zero and for unsafe-heavy code is bounded by the table lookup.

## 4. Integer-to-pointer casts

`&T(some_int)` and `voidptr(some_int)` are the hardest case, and v1 is honest
about it: the pointer gets no capability of its own, so it is either

- accepted when the integer lies inside a live allocation (address-based lookup,
  which cannot catch laundering from A into B), or
- rejected by a separate `v vet` lint that reports integer-to-pointer
  conversions outside `.c.v` files and inside `unsafe` blocks with a
  suppression attribute.

Full provenance tracking (Fil-C's abstract interpreter over `ptrtoint` /
`inttoptr`) is future work. It is listed here because it is the known gap.

## 5. Diagnostics

Formatting is done into a fixed stack buffer with manual hex/decimal conversion,
then `panic()` is called with the result. This avoids allocating from the very
allocator being diagnosed. The existing V panic prints file/line of the panic
site; the check helper passes the V source location of the access, so the
"access site" is exact even when the check is hoisted.

## 6. Guarantees

In a checked unsafe build, for V-managed memory:

- An access through an unsafe pointer is either within the bounds of the object
  the pointer was derived from, or a panic.
- A free of an invalid, interior or already-freed pointer is a panic.
- An access after free is a panic while the block is quarantined (bounded, but
  deterministic in tests because tests do not allocate unboundedly).

Not guaranteed in v1:

- C-allocated memory and pointers returned by C libraries.
- Data races (use `-race`). A racing copy can pair one object's length with
  another object's data, so under a race the checks are best effort: they can
  panic, but they cannot guarantee memory safety.
- Integer laundering across objects (see section 4).
- Stack memory beyond V's own bookkeeping.
- Adversarial code that deliberately forges headers; this is a bug-finding mode,
  not a security boundary against code you run.

# Drawbacks

- More code in `builtin` and cgen, with a long tail of corner cases (generics,
  `[direct_array_access]`, defer cleanup, `-autofree` interaction).
- Header + table + quarantine overhead applies to every allocation in a checked
  `-gc none` build, not just unsafe ones, because any pointer may later enter
  unsafe code. This makes it unsuitable as an always-on production default
  without measurement.
- False positives are possible for memory allocated by C libraries that is then
  used in V unsafe code; the escape hatch (external pointers are unchecked)
  weakens the guarantee.
- It does not make V's C dependencies safe, and it can create a false sense of
  security if presented as more than it is.
- Checked builds will find bugs in `vlib` itself; the initial rollout may
  surface a long list before it is quiet.

# Rationale and alternatives

- **Do nothing.** `unsafe` remains the same as C. Manual-memory servers keep
  having silent corruption. This is the status quo, and the reason for the RFC.
- **ASan/UBSan via `-cflags`.** Keep supporting it, and document the
  combination, but it cannot see V aggregate bounds, is toolchain- and
  platform-dependent, and misses provenance-based OOB. It is complementary, not
  a replacement.
- **Full Fil-C-style InvisiCaps for every V pointer.** Rejected: it changes the
  ABI, `sizeof(&T)`, C interop and every aggregate; V already carries length and
  capacity in its fat values and its type system already prevents the pointer
  confusion that C needs capabilities to tame. Applying it only at the unsafe
  boundary is the part that pays off.
- **Rust-style ownership as the answer.** `-ownership` is useful and should
  keep improving, but it is static, optional, and cannot check C calls or
  runtime reuse. Dynamic checks catch what static analysis must miss.
- **Miri-style interpreter.** Excellent for tests, but V is compiled, and the
  goal includes hardened server binaries. The design here is a native subset
  with a similar spirit.
- **Zig's build modes.** A useful precedent for "safety checks are a build
  mode", but V's unsafe boundary is narrower and already explicit, which lets
  the checks be scoped more tightly.
- **Boehm GC everywhere.** It prevents UAF for reachable objects, but it does
  not catch OOB or misuse of freed-but-still-reachable memory, and `-gc none`
  is an explicit deployment choice this RFC supports rather than replaces.

# Prior art

- **Fil-C** (Pizlo): GIMSO semantics over LLVM IR, InvisiCaps, and the FUGC
  collector prove that a whole C userland can be made memory safe with a panic
  guarantee and ~4x overhead in the bad case. This RFC borrows the guarantee
  statement, the overflow-safe bound checks, the free poisoning idea and the
  diagnostic shape, while deliberately not borrowing the capability ABI or the
  GC.
- **CHERI / Morello**: hardware capabilities; strong but requires new hardware
  and a new ABI.
- **SoftBound**: compiler instrumentation with disjoint metadata; the direct
  ancestor of InvisiCaps.
- **AddressSanitizer / HWASan / MTE**: redzones and shadow memory; fast and
  widespread, but address-based, not provenance-based.
- **Valgrind Memcheck / Dr. Memory**: binary instrumentation; no compiler
  knowledge of V types.
- **Miri** for Rust: UB detection in unsafe code during tests, with aliasing
  models; the inspiration for "checked mode" rather than "checked language".
- **Zig** safety modes, **D** `@safe`/`@trusted`, **Ada** runtime checks: prior art
  for scoped dynamic checking around explicitly unsafe operations.

# Unresolved questions

- Final flag name: `-checked-unsafe` vs `-hardening` vs reusing `-d
  checked_unsafe` only. The RFC uses `-checked-unsafe` throughout.
- Should access checks be on by default for all `unsafe` code in test builds
  (`v test`), like a debug mode? The allocator checks are cheap to enable in
  tests; cgen checks may be surprising for existing panic-message tests.
- Quarantine sizing and table implementation: measure first.
- Should the registry-based check be part of v1 or should v1 be limited to
  statically known bounds plus the allocator?
- Is the `v vet` integer-laundering lint in scope for this RFC or a follow-up?
- How do the checks interact with `[direct_array_access]`, `-autofree` cleanup
  and `defer` blocks? These need tests before stabilization.
- Platform matrix: does the allocator ship everywhere the C backend does, or
  is Windows deferred to a follow-up?

# Future possibilities

- Provenance-carrying pointers in checked builds (a parallel "capability" word
  for values that cross unsafe code), making integer laundering sound.
- FFI contracts: extend RFC 005's lifetime annotations so `C.` call sites can be
  checked at the boundary (pointer + length arguments validated before the call).
- A `v test -checked` recipe and fuzzing integration, so checked mode runs where
  bugs are exercised.
- Stack allocation checking and redzones for `@[heap]`-free locals.
- Integration with `-race` and with hardware tagging (MTE) where available.
- Reuse of the allocator metadata for `-autofree` verification (does autofree
  ever free a still-borrowed value?).
- Eventually, if FUGC-style accurate GC is adopted, the same safepoint
  infrastructure could serve both the collector and checked mode.
