# RFC: Refinement Checking for Generic Instantiations

Status: RFC, docs only. Companion to RFC 014 (opt-in refinement types), which is not merged
in `vlang/v` yet. This RFC closes one hole: a refined type used as a type argument.

## Background

V has one range type today and a second one proposed:

- `type Percent = int in 0..100` is in master (`doc/formal_verification.md`, "Integer range
  subtypes"). A dynamic `Percent(n)` is checked at runtime and panics outside the range.
- `@[range: '1..10'] type Port = u16` is RFC 014. Two open PRs implement it. In
  [vlang/v#32519](https://github.com/vlang/v/pull/32519) a dynamic `Port(n)` is a compile error
  that points at `Port.from(n)!`. In [vlang/v#35957](https://github.com/vlang/v/pull/35957) it is
  a cast checked at runtime, as in master. Master itself ignores the attribute.

"Refined type" below means either form.

## Problem

Current master:

```v
type Percent = int in 0..100

fn convert[T](v int) T {
	return T(v)
}

fn main() {
	println(convert[Percent](101))
}
```

This prints `101`. A plain `Percent(n)` with `n := 101` panics.

The same hole at the current head of #32519 (`a17f0afd`):

```v ignore
@[range: '1..10']
type Port = u16

fn Port.from(value u16) !Port {
	return if value < 1 || value > 10 { error('bad port') } else { Port(value) }
}

fn inner[T](v u16) T {
	return T(v)
}

fn convert[T](v u16) T {
	return inner[T](v)
}

fn main() {
	println(convert[Port](u16(11)))
}
```

This prints `11`. Commit `80dc943b` of that PR added a guard for explicit type arguments (Option A
below). It rejects a direct `inner[Port](u16(11))`, but not the nested call above, nor an inferred
`T`.

## Root cause

A generic body is checked once with `T` open, so no operation in it is known to produce a
refined type. What happens to the instances differs per form:

- **`@[range]` in #32519.** V does check instances again: `transform/monomorphize.v` calls
  `TypeChecker.check_concrete_instance_members` (`types/checker_parallel.v`) on each concrete
  clone. In the example, that check does find the error, ``cannot cast `u16` to `Port` ``. It is
  then dropped, because the function keeps only an allow-list of error kinds and refinement
  errors are not on it.
- **`int in a..b` in master.** The parser (`parser/ranges.v`) inserts the runtime checks and reports
  the compile errors, such as `x++` or an out-of-range literal. It compares type names as written.
  `T` is never the name of a range type, so a generic body gets neither, and nothing adds them when
  `T` becomes `Percent`. #35957 extends this same lowering.
- **Library generics.** The instance check covers the program's generics and the library
  instances that the program's own code asks for (`arrays.sum(ports)`). Instances that library
  code asks for in turn, such as the inner functions of `json2.decode[Config]`, are not checked.

A constraint does not help. For `fn conv[T Num](v u16) T`, the open body is checked against the
types that `Num` allows, not against `Port`.

## Rule

**In an instance, every operation on `T` follows exactly the rules of the concrete type.**

If writing `Port` in place of `T` gives an error, the instance gives that error. If it gives a
runtime check, the instance has that runtime check. If it is accepted, the instance is accepted.
This applies to casts, returns, arguments, assignments, compound assignments, `++` and `--`,
arithmetic results, zero values, and values stored in structs, arrays and maps.

Consequences:

- RFC 014 alone decides between a compile error and a checked cast. Generic code follows it.
- `T(5)` with `T = Port` is accepted, because `Port(5)` is. So is any code that only moves values
  of type `T`, such as `fn identity[T](v T) T { return v }`.
- `unsafe { T(v) }` means what `unsafe { Port(v) }` means. In #32519 that is the escape hatch. In
  master `unsafe { Percent(n) }` is still checked, so there is no escape. Generics add none.
- The rule does not depend on constraints, or on how the instance was requested: explicit or
  inferred type arguments, a nested generic call, a method, a static method, or a function value.
- Generic code that must accept unchecked input can call `T.from(v)!`. This works in #32519 now.

### Diagnostics

The error is placed at the operation in the generic body. It names the instance, and a detail
points at the call in the program that created it:

```text
a.v:9:9: error: cannot cast `u16` to `Port`; use `Port.from(value)!` to check the value at runtime
    9 |     return T(v)
      |            ~~~~
details: in `inner[T]` with `T = Port`, called from `convert[T]` with `T = Port`, at a.v:17:10
```

### Library generics and reflection

Library instances follow the same rule. `arrays.sum(ports)` adds into a `T`, so with #32519's
semantics it is an error at `head += e`, with the detail pointing at the program's call. With
checked casts, it is accepted or rejected as the same statement on a `Port` variable would be.

Writes through compile-time reflection are writes to the field's type: in
`$for f in T.fields { t.$(f.name) = v }`, a field of type `Port` is checked as `t.port = v`.

This covers decoders. `json2.decode[Config]` with a `Port` field stores an unchecked number today.
Under the rule, its cast or store to `T` is either rejected for `Port` or checked at runtime.
Neither is a good decoder, so `json2` should use `T.from` for refined types and return a decode
error. That is a follow-up in `vlib/json2`. Until then, an error or a panic replaces a silent
out-of-range value.

## Implementation

Extend the existing instance check. No new pass is needed.

1. **Retain refinement errors.** Give them their own `TypeErrorKind`, and keep that kind in
   `check_concrete_instance_members`. Do not match on message text: the same list also drops false
   errors that mention the refined type.
2. **Keep the alias in the clone.** The checker must see `Port`, not `u16`, in every type of the
   clone. Casts, parameters, returns and fields of `Box[T]` already do. Some nested library types
   do not: the instance of `datatypes.Queue[Port].pop` is reported as using a
   `LinkedList[Port]` receiver as `LinkedList[u16]`. Any such spelling that hides a refinement
   error must be fixed.
3. **Run the range lowering on the clone.** For types whose casts are checked at runtime, the
   lowering in `parser/ranges.v` must also run on a clone that has a refined type argument, with the
   bounds taken from the alias declaration. It is now a set of parser methods that use the
   declarations of one file, so it has to move to code that the transform can call. It does two
   things, and both are needed. Its compile errors (`x++`, an out-of-range literal, an implicit
   zero) belong to the instance check, so `v -check` reports them too. Its runtime checks belong to
   the build's own specialization, since the instance check works on a separate copy of the tree.
   The `v_checked_range` helpers must be kept when only an instance uses them.
4. **Check library instances only when needed.** Follow instances requested by library code when a
   type argument is, or contains, a refined type: `Port`, `[]Port`, or a struct with a `Port`
   field. Other library instances stay unchecked, as now.

All of this is behind "the program declares or imports a refined type". Without one, there is no
extra instance, body walk or check.

Step 1 was tried on #32519 by keeping the errors that name the refined type, with the call-site
guard removed. Every case in the list below was then rejected, except `json2.decode`, which needs
step 4, and `return 11`, which #32519 also accepts in a plain `fn f() Port`. `T(5)` and
`identity[Port]` compiled.

## Alternatives

**Option A: a guard at the call site.** Reject a generic call with a refined type argument if the
callee's body casts to that parameter. #32519 has a version of this. Not recommended:

- It is unsound. It looks for casts in one body, so it misses nested generic calls, returns,
  arithmetic, `++`, zero values, struct fields, reflection and decoders. The version in #32519 also
  misses inferred arguments, methods and function values.
- It rejects valid code: `fn f[T]() T { return T(5) }` with `f[Port]()`.

At most it is an interim diagnostic, documented with these gaps, until the instance check lands.

**Option C: reject every cast to an unconstrained type parameter.** This breaks ordinary generic
conversions that have nothing to do with refinements. Rejected.

**Compile error or checked cast.** With a compile error, a generic function that casts to `T`
cannot be used with a refined type until it uses `T.from`. With a checked cast, it works and panics
on a bad value. Both satisfy RFC 014, which forbids only a silent bypass. Choosing differently for
generic code would give `T(v)` and `Port(v)` different meanings, so this RFC does not choose.

**Document the hole.** Rejected: a refined type whose range can be silently violated has no value.

## Drawbacks

- An error can appear inside a library body that the user did not write. The detail line with the
  program's call is therefore required, not optional.
- Programs that use refined types with library generics check more instances.

## Acceptance criteria

Each case is tested with an explicit refined type argument where the syntax allows one, and is
rejected or checked at runtime, as the same code written with the concrete type must be:

- `return T(v)`, called with an explicit argument, with an inferred one, through another generic
  function, as a method of `Box[T]`, as a generic method `c.conv[T]`, as a static generic method,
  through a function value, and with a constrained `T`;
- `return 11` from `fn f[T]() T`;
- `x++` and `x += 1` on a `T`, and `return a + b` with `a` and `b` of type `T`;
- `[]T{len: 2}` and a missing key of `map[string]T`, when the range excludes zero;
- `Box[T]{v: v}` and `b.v = v` with a raw `v`;
- a `$for` field assignment to a refined field;
- `json2.decode` into a struct with a refined field.

Some of these are unchecked in concrete code too: in master a missing map key, a `$for` field
assignment, a field of a generic struct (`Box[Percent]{v: n}`, `b.v = n`) and a raw value returned
as `?Percent` or `!Percent`; in #32519 `return 11` and `Box{v: 11}`. Those are gaps in the concrete
checks. They are fixed there, and the instance follows.

Also:

- `T(5)` and `identity[Port]` compile and run.
- The tests cover `int in a..b`, and `@[range]` once RFC 014 is merged.
- The diagnostic names the instance and the program's call, also for a library body.
- A program without refined types gets no additional work, measured as described in
  `vself_speed.md`.

## References

- RFC 014: [014-refinement-types.md](014-refinement-types.md)
- `@[range]` implementations, both open: [vlang/v#32519](https://github.com/vlang/v/pull/32519),
  [vlang/v#35957](https://github.com/vlang/v/pull/35957)
- In `vlang/v`: `vlib/v/transform/monomorphize.v` (`emit_generic_fn_specialization`),
  `vlib/v/transform/library_bodies.v`, `vlib/v/types/checker_parallel.v`
  (`check_concrete_instance_members`), `vlib/v/parser/ranges.v`,
  `doc/formal_verification.md`
