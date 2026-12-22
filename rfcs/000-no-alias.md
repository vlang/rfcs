# RFC: `@[no_alias]` for non-overlapping reference parameters

Status: RFC, docs only. V has no aliasing contract today. `unsafe` is the only
escape hatch, and the C backend emits no `restrict`, so the C compiler must
assume every write through one pointer may change anything read through another.

## Motivation

Dense numerical kernels are the motivating case:

```v ignore
fn axpy(n int, alpha f64, x &f64, y &f64) {
	for i in 0 .. n {
		y[i] += alpha * x[i]
	}
}
```

If `y` may overlap `x`, the loop cannot be vectorized: every store to `y`
invalidates a loaded `x`. BLAS kernels are the hot path of every linear-algebra
library, and Fortran gets vectorized versions of them partly for free because
Fortran assumes no aliasing by default. In C, the equivalent promise is spelled
`restrict`, and it is what lets GCC and Clang emit packed SIMD for such loops.

V compiles to C. The missing piece is a way for the V programmer to state the
same promise, explicitly and locally, without writing C.

## Syntax (illustrative)

```v okfmt
@[no_alias]
fn axpy(n int, alpha f64, x &f64, y &f64) {
	for i in 0 .. n {
		y[i] += alpha * x[i]
	}
}
```

```v okfmt
@[no_alias]
fn gemv(m int, n int, a []f64, x []f64, y &f64) {
	// a, x and y do not overlap
}
```

The attribute takes no arguments and is written on the function or method
declaration, next to `@[direct_array_access]`.

## Contract

`@[no_alias]` promises that, for the duration of the call:

- no two reference parameters of the function (pointer, slice, array, map,
  string data, or struct passed by reference) refer to overlapping memory;
- the returned reference, if any, does not alias any parameter;
- for methods, the receiver counts as a parameter.

The compiler does not verify this promise (except for the debug checks below).
Breaking it is undefined behavior, exactly as breaking `restrict` in C is. The
attribute is therefore in the same class as `unsafe`: an expert tool with a
documented contract, not a default.

## Rules

- Opt-in and function-level. Code without the attribute generates exactly the
  same output as today.
- The checker rejects `@[no_alias]` on a function with fewer than two
  reference parameters (nothing to promise), and on function values or
  closures, where the parameters at the call site are hidden.
- Generics: the contract applies after monomorphization, to each
  specialization.
- C backend: emits the compiler's `restrict` spelling on the corresponding C
  parameters (`restrict` for GCC/Clang, `__restrict` for MSVC). The existing
  `_cflags`/`_cfun` machinery already knows how to select compiler-specific
  spellings.
- Other backends (native, JS, WASM) compile the attribute as a no-op. It never
  changes observable results, only what the optimizer may assume.
- Debug builds may emit an overlap check for parameters whose extent is known
  (slices have `len`; raw pointers do not). On overlap the program panics with
  the function and parameter names instead of silently misbehaving. With
  `-prod` the check is erased. Raw-pointer parameters cannot be checked and are
  documented as unchecked.
- Interactions: a call passing the same variable for two parameters, or a
  parameter that is a slice of another (`y[i..]`), violates the contract. The
  debug check catches these when extents are known.

## Alternatives

- **Automatic inference.** Rejected: proving non-aliasing needs whole-program
  analysis, can silently change semantics when wrong, and adds compile-time
  cost to every program. An explicit attribute is checkable by a human.
- **Per-parameter form** (`@[no_alias: 'x,y']`). More precise (only the named
  pairs must be disjoint) but needs array-typed attribute schema fields and
  more syntax. It can be added later without breaking the no-argument form.
- **`unsafe` + `C.restrict` in a `.c.v` file.** Works today, but leaks C into V
  code, is per-platform, and gives no debug check.
- **Copy-in / value semantics.** Passing everything by value removes aliasing
  but changes the performance model and memory use, which is unacceptable for
  O(n²) matrices.

## Drawbacks

- Undefined behavior becomes reachable from safe-looking V code. Mitigations:
  opt-in, a documented contract, debug overlap checks where extents exist, and
  no effect on results.
- It can be misused to silence a compiler rather than to state a true fact.
  The same criticism applies to `@[direct_array_access]`, which the language
  already accepts.

## Acceptance

- The attribute is parsed, stored, and validated (reference-parameter count,
  rejected on function values).
- Without the attribute, generated C is unchanged in all compiler tests.
- With the attribute, generated C contains the platform's `restrict` spelling
  and a vectorized kernel benchmark shows the expected speedup.
- The debug overlap check panics on a deliberately violating call and is
  absent under `-prod`.
- All backends compile annotated code; docs updated in `doc/docs.md`; tests in
  `vlib/v/tests/`.
