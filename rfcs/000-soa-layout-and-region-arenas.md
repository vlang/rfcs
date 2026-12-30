- Topic Name: soa_layout_and_region_arenas
- Start Date: 2026-12-30
- RFC PR: [vlang/rfcs#00000](https://github.com/vlang/rfcs/pull/00000)
- V Issue: [vlang/v#00000](https://github.com/vlang/v/issues/00000)

# Summary

Introduce an opt-in `@[soa]` Structure-of-Arrays (SoA) data layout derive and a
built-in freestanding `RegionArena` scratch allocator (`vlib/mem` / `vlib/builtin`)
so performance-critical V programs—especially SIMD kernels, physics/fluid solvers,
and freestanding WebAssembly targets—can achieve cache-local columnar memory layouts
and zero-fragmentation scoped scratch reclamation without relying on `free()` or
manual parallel-array boilerplate.

This RFC complements:
- `011-integer-overflow-policies.md` (`@[overflow: 'wrapping']` / `@[overflow: 'checked']`
  for deterministic arena bump-pointer arithmetic and column index bounds),
- `002-function-contracts.md` (`@[noalloc]` / `@[nosuspend]`),
- `013-typed-custom-attributes.md` (compile-time attribute schemas), and
- `036-implicit-contexts.md` (`context.temp_allocator` / `with` scoped arena binding).

# Motivation

1. **Array-of-Structs (AoS) cache waste and manual SoA boilerplate**:
   High-throughput numerical kernels (Eulerian Navier-Stokes grids, Lattice Boltzmann
   D2Q9 distributions, particle systems, and ECS components) operate across one or two
   hot fields per pass (`u`, `v`, `density`, `solid`) over tens of thousands of cells.
   Storing `[]Cell` as AoS interleaves cold fields into every cache line and blocks
   auto-vectorization / SIMD128 loads. Maintaining N parallel `[]T` arrays by hand is
   error-prone because length invariants (`a.len == b.len`) are unsealed and easily
   broken by partial `push`, `delete`, or slice resizing.

2. **Freestanding and WebAssembly bump-only allocation today**:
   In `vlang/v`, `vlib/v/types/checker_noalloc.v` (`has_noalloc_contracts`,
   `check_noalloc_contracts`) already enforces `@[noalloc]` and `@[noalloc: 'strict']`
   statically, while `vlib/v/gen/wasm/ssa_gen.v` (`SSAGen.emit_allocator`, `heap_global`)
   lowers allocations to a linear-memory bump pointer where `C.free` (`ssa_gen.v:1300`)
   is a no-op and `C.realloc` (`ssa_gen.v:1321`) allocates fresh memory and copies.
   Long-running WASM simulations and frame-based servers that perform temporary scratch
   allocations outside `@[noalloc]` loops either leak linear-memory pages monotonically or
   must hand-roll static global scratch buffers.

3. **Proven design in `anomalyco/blood`**:
   Blood demonstrates how both primitives reinforce each other in production:
   - `std/soa.blood` provides `@derive(std.SoA)` (`std.derive_soa`), generating a
     sealed columnar storage type `{T}.SoA`, read-only slice bundle `{T}.SoA.View`,
     disjoint mutable column view `{T}.SoA.View` via `view_of_mut`, row reference
     `{T}.SoA.Ref`, and zero-copy cursor `{T}.SoA.Iter`.
   - `std/rt/arena.blood` provides stack-discipline region arenas (`arena_alloc`,
     `arena_slow`, `arena_grow`, `slab_new`, `ARENA_SLAB_BYTES`, `ARENA_TAIL_BYTES`,
     `ARENA_SPARE_MAX_BYTES`) with watermark save/restore and freestanding `wasm32`
     block adoption (`std.os.target_os() == 3u8`).

# Guide-level explanation

## 1. `@[soa]` Structure-of-Arrays Data Layout

Annotating a plain value struct `T` with `@[soa]` instructs the compiler to generate
a companion columnar container `TSoA` (exact naming convention open in Unresolved
Questions) and zero-copy slice views:

```v okfmt
@[soa]
struct Cell {
pub mut:
	u       f32
	v       f32
	density f32
	solid   u8
}

fn step_velocity(mut grid CellSoA, dt f32) {
	mut cols := grid.mut_view()
	// Disjoint column slices enable direct indexing & SIMD vectorization
	// without changing column lengths independently.
	for i in 0 .. grid.len() {
		cols.u[i] += cols.density[i] * dt
	}
}
```

### Generated API Surface

For a struct `T` with fields `f1: T1, ..., fk: Tk`, `@[soa]` synthesizes:

| Type / Method | Purpose | Lockstep Guarantee |
| --- | --- | --- |
| `TSoA` | Private parallel `[]Ti` columns | Sealed fields; length only changes through `TSoA` methods |
| `TSoA.new()` / `with_capacity(n int)` | Pre-allocates all columns to `n` | All columns share identical initial capacity |
| `TSoA.len() int` / `is_empty() bool` | Logical row count | Returns shared row count |
| `TSoA.push(row T)` / `pop() ?T` | Appends/pops one row across all columns | Atomic across columns |
| `TSoA.swap_remove(idx int)` | O(1) unordered removal | Bounds-checked once before mutating any column |
| `TSoA.clear()` / `reserve(n int)` | Resets lengths or grows capacity | Keeps existing buffers in lockstep |
| `TSoA.view() TSoAView` | Struct of immutable `[]Ti` slices `0..len` | Zero-copy read-only column access |
| `TSoA.mut_view() TSoAMutView` | Struct of `mut []Ti` slices `0..len` | Allows disjoint writes (`cols.u[i]`, `cols.v[i]`) without resize |

## 2. `RegionArena` Freestanding Scratch Allocator

`RegionArena` provides deterministic LIFO watermark reclamation and bounded slab reuse
that works identically under `-gc none`, native C/SSA, and `-b wasm`:

```v okfmt
import mem

fn render_frame(mut arena mem.RegionArena, width int, height int) {
	mark := arena.mark()
	defer {
		arena.rewind(mark)
	}
	// Scratch slice lives only until rewind(mark); zero calls to free()
	mut tmp := arena.alloc_array[f32](width * height)
	_ = tmp
}
```

When paired with `036-implicit-contexts.md` (`context.temp_allocator`), scoped `with`
blocks can install a `RegionArena` without plumbing `arena` parameters manually.
When paired with `011-integer-overflow-policies.md`, `RegionArena.alloc_bytes` uses
explicit `@[overflow: 'checked']` on size/alignment rounding (`align_up`) and
`@[overflow: 'wrapping']` only where modular pointer arithmetic is explicitly
verified (mirroring Blood's `@overflow(wrap)` on `arena_alloc` and `@overflow(trap)`
on `arena_slow`).

# Reference-level explanation

## `@[soa]` Eligibility & Lowering Rules

1. **Eligible types**: Non-empty `struct` declarations (`vlib/v/ast`, checked in
   `vlib/v/types/checker.v`) without `union`, C-layout (`@[typedef]` / `C.*`),
   sum-type variants, or unowned raw-reference invariants that would break parallel
   column relocation.
2. **Column sealing**: Generated `TSoA` stores private `[]Ti` fields (`pub mut`
   methods only). Direct field mutation of column lengths (`grid.u << x`) is a
   compile error, preventing desynchronized column lengths (matching `std/soa.blood`).
3. **Bounds & lockstep invariants**: `swap_remove(idx)` and `get(idx)` validate
   `0 <= idx && idx < s.len` before touching any column so a failing index never
   leaves columns with mismatched lengths.
4. **Alignment**: Each column allocates with `alignof(Ti)` (`vlib/v/ssa/` layout
   info). Field-level `@[align: N]` where `N > alignof(Ti)` is rejected in v1 unless
   the backing allocator honors over-aligned slices (same explicit boundary documented
   in `std/soa.blood`).
5. **Interaction with `@[noalloc]`**: Reading `view()`, `mut_view()`, `get()`, and
   `set()` are `@[noalloc]`-compatible; `push()` and `reserve()` are allocating and
   therefore rejected inside `@[noalloc]` callers (`vlib/v/types/checker_noalloc.v`).

## `RegionArena` Memory Model

1. **Primary block + watermark**: A `RegionArena` holds a base pointer, byte capacity,
   and byte watermark (`used`). Fast-path `alloc_bytes(size, align)` aligns
   `base + used` up to `align` (power of 2) and bumps `used`.
2. **Overflow slabs & spare cap**: Allocations exceeding remaining capacity in the
   current block allocate a chained slab segment (default `1 MiB`, matching
   `std.rt.ARENA_SLAB_BYTES` in `std/rt/arena.blood`). Rewinding a watermark parks
   excess slabs as reusable spares up to a bounded cap (`4 MiB`, matching
   `ARENA_SPARE_MAX_BYTES`) before returning memory on non-bump targets.
3. **Freestanding WASM compatibility**: On `-b wasm`, `RegionArena` allocates its
   initial backing block once (via linear-memory `__v_alloc` or caller-provided static
   `[N]u8` buffer) and never relies on `C.free` (`vlib/v/gen/wasm/ssa_gen.v:1300`).
   Steady-state simulation loops that `mark()` / `rewind()` inside a pre-sized block
   produce **zero** `memory.grow` calls and zero heap growth.
4. **Overflow safety**: Size + alignment calculations check for overflow before
   bumping (`size > max_usize - align` or `begin + size > cap`) rather than wrapping
   into a smaller allocation (consistent with the existing guard in
   `vlib/v/gen/wasm/ssa_gen.v:1476` and `011-integer-overflow-policies.md`).

# Drawbacks

- Synthesizing `TSoA` and view types increases symbol count in generated AST/IR and
  requires VLS (`vlang/vls`) and `v doc` awareness so IDE autocomplete discovers
  `TSoA` methods cleanly.
- `RegionArena` rewind invalidates pointers/slices obtained after `mark()`; without
  full lifetime borrowing (`compiler/own/check.blood`), escaping a scratch slice past
  `defer { arena.rewind(mark) }` remains a programmer bug unless paired with `-autofree`
  / future escape checks (`005-ffi-memory-lifetime-contracts.md`).

# Rationale and alternatives

- **Why compiler-synthesized `@[soa]` over manual helper structs?**
  Manual parallel arrays duplicate `len`, `cap`, `push`, `swap_remove`, and `clear`
  logic across every codebase and allow column lengths to drift silently. A single
  `@[soa]` attribute preserves V's zero-macro simplicity while guaranteeing lockstep
  invariants.
- **Why `RegionArena` over changing WASM's default allocator to `dlmalloc` first?**
  A general-purpose free-list allocator (`dlmalloc`) adds code size and per-alloc
  header overhead for every temporary buffer, whereas a region arena has O(1) bump
  allocation, O(1) bulk rewind, and zero fragmentation for frame-scoped workloads.
  Both can coexist.

# Prior art

- **Blood (`anomalyco/blood`)**: `std/soa.blood` (`@derive(std.SoA)`, `std.derive_soa`)
  and `std/rt/arena.blood` (`arena_alloc`, `arena_slow`, `arena_grow`,
  `ARENA_SLAB_BYTES`, `ARENA_SPARE_MAX_BYTES`).
- **Zig**: `std.MultiArrayList` for SoA storage and `std.heap.ArenaAllocator` /
  `FixedBufferAllocator` for region allocation.
- **Odin**: `#soa` built-in modifier on arrays/slices and `context.temp_allocator`
  (`mem.Scratch_Allocator`).
- **V in-tree precedent**: `vlib/v/profiler/context.v` (`Allocator` interface),
  `vlib/v/types/checker_noalloc.v` (`@[noalloc]`), and `036-implicit-contexts.md`.

# Unresolved questions

1. Naming convention for generated types: `TSoA` vs `soa(T)` vs `T.SoA` namespace
   lookup.
2. Whether `RegionArena` lives in `vlib/mem` or `vlib/builtin` so `-b wasm`
   freestanding programs can use it with minimal import footprint.
3. Interaction between `@[soa]` and generic structs `struct Grid[T]`.

# Future possibilities

- Compiler escape analysis warning when a `RegionArena`-backed slice is returned
  past its `mark()` / `rewind()` scope.
- Automatic SIMD vectorization of loops over `TSoAMutView` columns when combined
  with the WebAssembly SIMD128 RFC (`v128`).
