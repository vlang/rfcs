# RFC: Refinement Checking for Generic Instantiations

Status: RFC, docs only. No generic-instantiation refinement check in tree.
RFC 014 defines refinement types; this RFC closes one instantiation hole.

## Background

`@[range]` refinements (RFC 014, PR #32519) are checked on casts, literals,
struct initialization, array and map construction, assignment, and `from`
constructors.

A generic function body is checked once with its type parameters open
(`vlib/v/types/checker_generic_bodies.v`). With an unconstrained `T`, the body
is left to its instances. Instances are produced by monomorphization in the
transform phase, after type checking, and that phase does not consult the
checker's refinement tables. A cast to `T` is therefore never seen as a cast to
the refined type it becomes.

## Problem

```v
@[range: '1..10']
type Port = u16

fn convert[T](value u16) T {
	return T(value)
}

fn main() {
	p := convert[Port](u16(11))
	println(p)
}
```

`convert[Port](u16(11))` compiles today and yields `Port(11)`, outside `1..10`,
without `unsafe`. The same applies to an inferred type argument and to generic
methods. RFC 014's no-bypass requirement says ordinary casts, direct
construction, and generic conversion must not silently circumvent the range.

## Root cause

- `check_cast_expr` runs the refinement check only when
  `tc.refined_alias_info(target) != none`; for `T` that is `none`.
- `check_generic_fn_body` closes only constrained parameters; an unconstrained
  `T` is skipped.
- The concrete instance exists only after monomorphization
  (`vlib/v/transform/monomorphize.v`), which has no refinement state.

## Design options

### Option A: call-site instantiation guard

When a generic call resolves a type argument to a refined alias, inspect the
callee's body for casts whose target is the corresponding type parameter and
reject the call, pointing at `Type.from(value)!`.

Pros: contained in the checker; no phase change; sound.
Cons: conservative, so statically valid casts are rejected too; needs a
function-name to declaration map and a body scan per call; inferred type
arguments must be resolved first.

### Option B: re-check after monomorphization

Run the refinement checks again on the substituted instance body.

Pros: precise; no false positives.
Cons: monomorphization happens in `transform`, so sharing refinement metadata
and checker state across that boundary is an architectural change. It also
re-checks bodies the checker deliberately checks once, for compile time.

### Option C: reject every cast to an unconstrained type parameter

Pros: trivial to implement.
Cons: breaks ordinary generic conversions that have nothing to do with
refinements. Rejected.

## Recommendation

Option A, restricted to calls whose type argument resolves to a refined alias,
with the same `unsafe` escape as the rest of RFC 014. It is the smallest sound
change, and Option B can replace it later without changing user code.

## Drawbacks

- Conservative rejection may surprise generic library code instantiated with
  a refined type.
- The scan must follow method receivers and generic struct methods, not only
  free functions.
- Inferred type arguments need the same treatment as explicit ones, or the
  hole remains through inference.

## Alternatives

Documenting the hole as a known limitation. Rejected: it is an unsoundness in
an opt-in safety feature, and the diagnostic can point at the supported
constructor.

## Acceptance criteria

- `convert[Port](u16(11))` is rejected, naming `Port` and suggesting
  `Port.from(value)!`.
- A generic function that does not cast to its type parameter still compiles
  when instantiated with a refined alias.
- The rule covers inferred type arguments, generic methods, and `mut`
  parameters.
- An explicit `unsafe` cast keeps today's behavior and is documented as the
  escape hatch.
- Tests: rejected and accepted forms in
  `vlib/v/types/checker_refined_range_test.v`.

## References

- RFC 014: `014-refinement-types.md`
- PR #32519: https://github.com/vlang/v/pull/32519
- `vlib/v/types/checker_comptime.v` (`check_cast_expr`)
- `vlib/v/types/checker_generic_bodies.v`
- `vlib/v/transform/monomorphize.v`
