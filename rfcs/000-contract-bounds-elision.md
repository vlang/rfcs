# RFC: contract-driven bounds-check elimination

Status: RFC, docs only. V already elides the bounds check of `a[i]` inside
`for i in 0 .. a.len { ... }`, and `requires`/`ensures` contracts exist with
runtime checks (erased in `-prod`). What does not exist is a connection between
the two: a `requires i < a.len` clause does not let the body drop the check.

## Motivation

Numerical kernels are written against lengths the caller supplies:

```v ignore
@[direct_array_access]
fn axpy(n int, alpha f64, x []f64, y []f64) {
	for i in 0 .. n {
		y[i] += alpha * x[i]
	}
}
```

Here `n` is not `y.len`, so the element stores keep their bounds checks, or the
author reaches for `@[direct_array_access]`, which drops *all* checks in the
function and is easy to get wrong. A contract states exactly what is known:

```v okfmt
fn axpy(n int, alpha f64, x []f64, y []f64)
	requires
		n >= 0
		n <= x.len
		n <= y.len
{
	for i in 0 .. n {
		y[i] += alpha * x[i]
	}
}
```

The checker already enforces the contract at entry, so inside the body
`i < n <= y.len` is a fact. Using it to remove the checks is the same proof the
`.len` loop does today, with the length supplied by the contract instead of the
loop bound.

## Proposed rule

The bounds-check decision for `a[expr]` may use these facts, in this order:

1. `expr` is provably in `0 .. a.len` by the existing loop-range analysis
   (`for i in 0 .. a.len`, unchanged).
2. `expr` is provably in range from the function's `requires` clauses, using
   the same conservative affine reasoning: comparisons between an index, a
   loop variable, and `.len`, plus constant bounds.
3. Otherwise the check stays.

The analysis is local to one function, syntactic, and conservative: it never
assumes anything a clause does not literally state, and it stops at any call
that could mutate the array (`append`, passing it as `mut`, a method taking
`mut`). If it cannot prove the fact, the check remains. There is no new
attribute and no new syntax.

## Rules

- Code without contracts generates exactly the same C as today.
- `-prod` erases the contract *and* the check: a caller that violates
  `requires` gets undefined behavior in `-prod`, exactly as it already would
  from any other contract-dependent code. In normal builds the entry check
  panics first. This must be documented next to the feature.
- `-force-bounds-checking` (already present) keeps every check, ignoring both
  contracts and `@[direct_array_access]`.
- `@[direct_array_access]` keeps its current meaning (drop all checks in the
  function) and is not involved in this analysis.
- The proof only covers the array named in the contract. `requires
  n <= y.len` says nothing about `x`.
- Slices taken inside the body (`y[i..]`) carry the proven facts forward:
  in `y[i..j]`, `j - i` is a valid length when both are proven.

## Alternatives

- **An `@[no_bounds_check]` attribute.** Rejected: it hides which accesses were
  proven, is all-or-nothing like `direct_array_access`, and gives reviewers no
  guarantee to check.
- **Refinement types** (`@[range]`, RFC 014). Complementary: a parameter typed
  `int @[range: 0..len]` would feed the same analysis. This RFC does not depend
  on it.
- **Do nothing.** Rejected: it leaves the most common numerical loop shape
  (length as a parameter) dependent on an unsafe attribute.

## Drawbacks

- More analysis in the checker. It must stay linear and local to avoid slowing
  compilation; a capped, conservative pass is acceptable.
- Contracts become performance-relevant, so removing one could slow code down.
  Benchmarks must show the analysis is a win, not a tax.

## Acceptance

- `requires` facts elide checks in a kernel test, and the generated C is shown
  before/after.
- Without the clause, the check is unchanged.
- A test proves a violated contract panics in a normal build.
- `-force-bounds-checking` keeps checks with contracts present.
- Compiler tests unchanged; docs updated in `doc/docs.md`.
