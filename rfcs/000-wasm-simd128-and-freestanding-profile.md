- Topic Name: wasm_simd128_and_freestanding_profile
- Start Date: 2026-12-30
- RFC PR: [vlang/rfcs#00000](https://github.com/vlang/rfcs/pull/00000)
- V Issue: [vlang/v#00000](https://github.com/vlang/v/issues/00000)

# Summary

Define portable 128-bit vector intrinsics (`v128` / `math.simd`) lowered to
WebAssembly SIMD128 (`0xfd`-prefixed opcodes) in V's native WASM backend
(`vlib/v/gen/wasm/`), together with a documented **Zero-Alloc Freestanding WASM
Target Profile** (`-b wasm` + `@[noalloc]` + `@[export: '...']`) that guarantees
zero host imports, deterministic overflow semantics, and linear-memory stability.

This RFC builds directly on:
- `011-integer-overflow-policies.md` (`@[overflow: 'wrapping']`, `@[overflow: 'checked']`,
  `@[overflow: 'saturating']` for deterministic SIMD lane and checksum arithmetic), and
- `002-function-contracts.md` (`@[noalloc]` / `@[nosuspend]` contracts).

# Motivation

1. **V's native WASM backend currently leaves SIMD128 untapped**:
   V's dependency-free WASM backend (`vlib/v/gen/wasm/code.v`, `encode.v`, `ssa_gen.v`,
   `ssa_bits.v`) compiles pure V directly to `.wasm` in fractions of a second without
   Emscripten or `wasm-ld`. Currently, `vlib/v/gen/wasm/ssa_bits.v`
   (`bits_intrinsic_leaf_op`, `float_unary_opcode_width`, `mark_noinline_intrinsics`,
   `bits_intrinsic_signature_ok`) only recognizes scalar bit-counting intrinsics
   (`vlib/math/bits`) and scalar float unary ops (`sqrt`, `floor`, `ceil`, `trunc`,
   `round_to_even`). Data-parallel fluid solvers, image/RGBA compositing, matrix/tensor
   kernels (`vlang-science/vtl`, `vlang-science/vsl`), and byte scanners cannot emit
   WebAssembly `v128` instructions (`0xfd`).

2. **No formal contract for zero-import freestanding browser/edge WASM**:
   Browser simulations, Cloudflare/edge workers, and plugin sandboxes expect standalone
   `.wasm` binaries with `WebAssembly.Module.imports(mod).length == 0` and zero heap
   growth inside per-frame `step()` exports. Today, calling `println`, an unguarded
   bounds panic (`vlib/v/ssa/bounds_check.v:__ssa_bounds_panic`), or C-backed math
   functions silently pulls in WASI or host imports or invokes bump allocation
   (`vlib/v/gen/wasm/ssa_gen.v:emit_allocator`) where `C.free` is a no-op.

3. **Lessons from `anomalyco/blood`**:
   Blood pairs portable vector types (`std/simd.blood`: `simd<T, N>`, `splat`, `load`,
   `store`, `swizzle`, `bitmask`, `select`, `sat_add`, `fma`, with an explicit
   `0x00`/`0x01` bool-lane mask invariant) with first-class `Wasm32Unknown` / `Wasm32Wasi`
   lowering (`compiler/llvm/llvm_wasm32_tests.blood`: `PtrWidth.B32`,
   `SimdIsa.WasmSimd128`, `@llvm.wasm.swizzle`, `@llvm.wasm.bitmask.v16i8`,
   `@export` `"wasm-export-name"`) and zero-import freestanding WASM benchmarks
   (`bench/wasm/blood/bench.blood`) verified by deterministic checksums and `@overflow(wrap)`.

# Guide-level explanation

## 1. Portable `v128` Vector Types & Intrinsics (`math.simd`)

Introduce fixed-width 128-bit vector types (initially `F32x4`, `F64x2`, `I32x4`,
`U32x4`, `I16x8`, `I8x16`, `U8x16`) with pure-V scalar fallback when SIMD128 is
disabled and direct `0xfd` instruction lowering when `-d wasm_simd128` (or
`-wasm-simd128`) is enabled:

```v okfmt
import math.simd

@[noalloc]
pub fn saxpy_4(a f32, x &f32, y &f32, out &f32, n int) {
	va := simd.f32x4_splat(a)
	mut i := 0
	for i + 4 <= n {
		vx := unsafe { simd.f32x4_load(x + i) }
		vy := unsafe { simd.f32x4_load(y + i) }
		res := simd.f32x4_add(simd.f32x4_mul(va, vx), vy)
		unsafe { simd.f32x4_store(out + i, res) }
		i += 4
	}
	for i < n {
		unsafe {
			out[i] = a * x[i] + y[i]
		}
		i++
	}
}
```

### Overflow & Mask Semantics (Cross-Referencing RFC 011)

- Integer lane operations distinguish wrapping vs saturating explicitly, matching
  `011-integer-overflow-policies.md` and `std/simd.blood`:
  - `i32x4_add` / `i32x4_sub` / `i32x4_mul` use defined two's-complement lane
    wrapping (matching WASM `i32x4.add`/`sub`/`mul` and `@[overflow: 'wrapping']`),
    or trap/check when invoked inside a `@[overflow: 'checked']` scalar fallback.
  - `i8x16_add_sat_s` / `u8x16_add_sat_u` / `i16x8_add_sat_s` expose hardware
    saturation (`@[overflow: 'saturating']` semantics) directly.
- Lane comparison results (`f32x4_lt`, `i8x16_eq`) produce canonical all-ones /
  all-zeros lane masks (`v128.bitselect` / `bitmask`) with explicit conversion APIs
  rather than undefined raw-byte reinterpretation.

## 2. Zero-Alloc Freestanding WASM Target Profile

A module targeting browser/edge WASM opts into the freestanding profile with
`@[noalloc]` + `@[export: '...']`:

```v okfmt
@[export: 'sim_step']
@[noalloc]
@[direct_array_access]
pub fn sim_step(dt f32) {
	// Guaranteed:
	// 1. Zero calls to __v_alloc / memory.grow
	// 2. Zero WASI/host imports
	// 3. Deterministic C-ABI scalar/pointer signature
}
```

# Reference-level explanation

## WebAssembly SIMD128 Lowering (`vlib/v/gen/wasm/`)

1. **Valtype & SSA support**:
   - Extend `vlib/v/gen/wasm/encode.v` and `code.v` with `valtype_v128 = u8(0x7b)` and
     prefix encoder `v128_op(sub_opcode u32)` emitting `0xfd` + unsigned LEB128
     sub-opcode (e.g., `v128.load` `0x00`, `v128.store` `0x0b`, `i8x16.swizzle` `0x0e`,
     `i8x16.splat` `0x0f`, `f32x4.splat` `0x13`, `i8x16.bitmask` `0x64`,
     `f32x4.add` `0xe4`, `f32x4.mul` `0xe6`, `v128.bitselect` `0x52`).
   - Extend `vlib/v/ssa/ssa.v` (`TargetData.is_wasm()`, `TargetData.uses_ssa_backend()`)
     and `vlib/v/gen/wasm/ssa_bits.v` (`mark_noinline_intrinsics`, `bits_intrinsic_op`)
     so `math.simd` intrinsics are preserved through SSA inlining/optimization and
     lowered directly to single `0xfd` opcodes in `SSAGen`.
2. **Alignment & Memory Hints**:
   - `v128.load` / `v128.store` emit `align = 4` (16-byte) for aligned vector loads
     and `align = 0` or `2` for unaligned byte/f32-aligned loads (`load_scalar` /
     `store_scalar` alignment helper in `vlib/v/gen/wasm/ssa_gen.v`).
3. **Target Gating & Fallback**:
   - Behind `-d wasm_simd128` (or target feature flag), `math.simd` resolves to the
     WASM intrinsic implementations; otherwise pure-V scalar loops execute identically,
     ensuring every test runs on both scalar MVP WASM and SIMD128 runtimes.

## Freestanding Zero-Import Profile Rules

1. **Compiler Flag / Profile**: `-b wasm -d wasm_freestanding` (or `-freestanding`
   coupled with `-b wasm`).
2. **Static Import Audit**:
   - Any reachable call from an `@[export: '...']` function that would emit a WASI
     import (e.g., `fd_write`, `proc_exit`, `clock_time_get`) or an unresolved host
     panic hook (`__ssa_bounds_panic` from `vlib/v/ssa/bounds_check.v` when not
     proven/guarded) is diagnosed at compile time with the exact call chain (reusing
     the call-chain walker pattern from `vlib/v/types/checker_noalloc.v`).
3. **Allocation Contract**:
   - Exports annotated `@[noalloc]` (or compiled under `@[noalloc: 'strict']`)
     statically forbid calling `__v_alloc` (`SSAGen.emit_allocator` in
     `vlib/v/gen/wasm/ssa_gen.v:1471`), ensuring `memory.buffer.byteLength` remains
     invariant across steady-state invocations.
4. **C-ABI Export Rules**:
   - `@[export: 'name']` functions accept/return WASM scalar/pointer types (`i32`, `u32`,
     `i64`, `u64`, `f32`, `f64`, `&T`) directly without hidden heap boxing.
   - Multi-byte linear-memory exchange (e.g. `RGBA8888` framebuffers or input slices)
     passes `(ptr &u8, len int)` pairs, matching `bench/wasm/blood/bench.blood`.

# Drawbacks

- Adding `v128` (`0x7b`) to `vlib/v/ssa/` and `vlib/v/gen/wasm/` requires register/local
  slot sizing for 16-byte values in `SSAGen` frame layout.
- Older WebAssembly runtimes without SIMD128 require the scalar fallback build unless
  dual builds or runtime feature detection are used.

# Rationale and alternatives

- **Why explicit `math.simd` intrinsics before auto-vectorization?**
  Auto-vectorizing arbitrary V loops in `vlib/v/ssa/optimize/` is high complexity and
  fragile under overflow/bounds checks. Explicit `math.simd` types give immediate,
  predictable `0xfd` codegen while keeping pure-V scalar parity, and can later serve
  as the lowering target for auto-vectorization.
- **Why a freestanding profile check instead of runtime stubs?**
  Silent no-op stubs hide accidental `println`/allocation regressions in hot WASM
  loops. Fail-closed compile-time import/alloc checks catch regressions before CI or
  browser deployment.

# Prior art

- **Blood (`anomalyco/blood`)**: `std/simd.blood`, `compiler/llvm/llvm_wasm32_tests.blood`
  (`SimdIsa.WasmSimd128`, `llvm-objdump-23 -d` `v128` verification), and
  `bench/wasm/blood/bench.blood`.
- **Rust**: `core::arch::wasm32` (`v128`, `f32x4_add`, `i8x16_swizzle`) and
  `#![no_std]` `wasm32-unknown-unknown`.
- **Zig**: `@Vector(4, f32)` with `wasm32-freestanding`.
- **V in-tree**: `vlib/v/gen/wasm/ssa_bits.v` (already lowers verified `vlib/math/bits`
  and `vlib/math` functions to single WASM opcodes) and `vlib/v/types/checker_noalloc.v`.

# Unresolved questions

1. Should `math.simd` expose `V128` as a single opaque builtin type or distinct typed
   wrappers (`F32x4`, `I32x4`, `U8x16`) backed by compiler builtin support?
2. Should `-d wasm_simd128` be opt-in or default on `v -b wasm -prod` once baseline
   WASM engines (Node 16+, Chrome 91+, Firefox 89+, Safari 16.4+) all ship SIMD128?
3. Exact interaction with `011-integer-overflow-policies.md` when `@[overflow: 'checked']`
   is placed on a function calling `math.simd` helpers.

# Future possibilities

- Extending `math.simd` lowering to `arm64` (NEON) and `amd64` (SSE2/AVX2) backends
  in `vlib/v/gen/` (`native`).
- Dominator-tree bounds-check elimination (`vlib/v/ssa/bounds_check.v` inspired by
  Blood's `compiler/prove/verify_bir.blood`) so safe `for i in 0 .. arr.len` loops
  compile panic-free without `@[direct_array_access]`.
