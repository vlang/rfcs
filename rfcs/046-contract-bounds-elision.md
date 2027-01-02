- Topic Name: contract-bounds-elision
- Start Date: 2026-12-22
- RFC PR: [vlang/rfcs#46](https://github.com/vlang/rfcs/pull/46)
- V Issue: N/A (to be created by maintainers on acceptance)

# Summary

V already omits the bounds check of `a[i]` inside `for i in 0 .. a.len`. This RFC
does the same for `for i in 0 .. n` when the function has a `requires n <= a.len`
clause. The clause is then checked at run time in every build, including `-prod`.
There is no new syntax and no new attribute.

# Motivation

Numerical code often takes the length as a parameter:

```v
fn mismatches(n int, x []int, y []int) int {
	mut count := 0
	for i in 0 .. n {
		if x[i] != y[i] {
			count++
		}
	}
	return count
}
```

The compiler knows nothing about `n`, so `x[i]` and `y[i]` are both checked on
every iteration. The workaround today is `@[direct_array_access]`, which drops
every check in the function and leaves the author to prove that this is safe.

A contract can already say what is missing:

```v
fn mismatches(n int, x []int, y []int) int
	requires
		n <= x.len
		n <= y.len
{
	mut count := 0
	for i in 0 .. n {
		if x[i] != y[i] {
			count++
		}
	}
	return count
}
```

This compiles today, but the clauses do not remove any check. `n >= 0` is not
needed: `0 .. n` is empty for a negative `n`.

The gain depends on the loop. Measured with `-prod` (gcc 13, x86-64), `n` = 1000,
500,000 calls, comparing checked reads with one entry check and unchecked reads:

| Loop body | Checked | Entry check, unchecked reads |
| --- | --- | --- |
| `s += x[i] ^ y[i]` (`int`) | 260-286 ms | 77-86 ms |
| `s += x[i] * y[i]` (`f64`) | 286-326 ms | 269-300 ms |

The integer loop is about three times faster. The `f64` loop shows no clear gain.

# Proposal

## Safety rule

A bounds check is removed only because of a fact that was checked at run time.

- A `requires` clause that removes at least one bounds check is *used*. A used
  clause keeps its entry check in `-prod`.
- A used clause must stop the function when it fails.
- All other clauses are erased in `-prod`, as today.

So a violated used clause panics at entry in every build, and never becomes an
out-of-bounds read. In `-prod` this changes where the program panics: today the
clause is erased and the loop runs up to the bad index.

`v verify` does not replace the entry check: it cannot prove callers outside the
code it was run on.

## When a check is removed

All of these must hold. Otherwise the check stays.

1. **Loop.** It is `for i in low .. high`. `low` is a non-negative integer
   literal. `high` is a parameter `n` of type `int`, or `x.len` where `x` is an
   immutable array or string parameter.
2. **Clause.** A `requires` condition, or one of its parts joined by `&&`, is
   `high <= a.len`, `high < a.len`, `high == a.len`, or the same comparison
   mirrored (`a.len >= high`). It must name the same `high` as the loop.
   Anything under `||`, `!` or arithmetic is ignored, and clauses are not
   combined with each other.
3. **Array.** `a` is an immutable `[]T` or `string` parameter.
4. **Access.** It is a read of exactly `a[i]` in the loop body.
5. **Loop body.** It passes `range_index_body_keeps_bounds` for `a` and `i`, the
   test that `for i in 0 .. a.len` uses today.
6. **Function body.** It passes the same test for `a` and for the parameter in
   `high`, because the fact was established at entry, not at the loop.
7. **No `modifies`.** The function has no `modifies` clause. Functions with one
   may have `mut` struct parameters and attributes such as `@[assert_continues]`,
   where a failed clause does not stop the function.

`n` must be plain `int`, the type of `.len` and of `i`, so no comparison or
increment converts between integer types. Aliases and other integer types keep
their checks.

In a contract function without `modifies`, all parameters are immutable; `mut`
and `shared` parameters are rejected. So safe code cannot change `n` or `a.len`.

Point 6 also keeps the checks when the function itself takes `&a` or `&n` or
writes to them. The test refuses `defer`, `goto`, labels and inline assembly too,
so a function that uses one of them keeps its checks.

`unsafe` code can also change an immutable argument through an implicit reference:
in `g(a)` with `fn g(p &[]int)`, or in `unsafe { a.free() }`. This is not detected.
It is not detected inside the body of `for i in 0 .. a.len` today either. With this
RFC it also matters before the loop, because `a.len` is not read again there. Such
code is already wrong.

Function literals and generic functions stay checked: a literal can have its own
parameters named `n` or `a`, and contracts do not support generic functions.

These keep their checks: `a[i + 1]`, `for i := 0; i < n; i++`, an access `a[i]`
outside such a loop (even with `requires i < a.len`), and an array that no clause
names.

The equal-length form also works:

```v
fn total(names []string, counts []int) int
	requires
		names.len == counts.len
{
	mut sum := 0
	for i in 0 .. names.len {
		sum += names[i].len * counts[i]
	}
	return sum
}
```

`names[i]` is unchecked today. With this RFC `counts[i]` is unchecked too.

## Flags

- `-force-bounds-checking` and `-checked-unsafe` keep every bounds check in the
  C backend, including those a clause would remove, as they do for
  `for i in 0 .. a.len` today.
- With `-no-bounds-checking` there is nothing to remove.

With any of these flags no clause is used, so contracts behave as today: checked
in normal builds, erased in `-prod`.

`@[direct_array_access]` is unchanged. It cannot be put on a contract function
without `modifies`, so it never meets this rule.

# Implementation

The work belongs in `vlib/v/transform/range_index_bounds.v`, next to the existing
`.len` loop rule. It only applies to functions with a `requires` clause
and no `modifies` clause.

- The entry checks are the first statements of the function, and the transformer
  drops them in `-prod` before it reaches the loops. So a read-only walk of the
  body must find the used clauses first.
- C generation also removes `assert` statements in `-prod`, so a used clause needs
  a mark that both stages respect.
- The removed reads get the existing `node_flag_in_range_index` flag.
- An `ensures` clause adds a compiler-generated `defer` to the body. Point 6 looks
  only at the code the user wrote.

Only the C backend is affected: the other backends reject contracts.

These texts say that `-prod` erases contracts and must name the exception in the
same change: `doc/docs.md`, `doc/formal_verification.md`, and the `v-lang` and
`v-verify` skills in `vlib/v/skills/`.

# Drawbacks

- A used clause costs its condition once per call in `-prod`. For very short
  loops that can be more than the removed checks.
- Editing a clause can change the speed of a function.
- `-prod` no longer erases every contract.

# Alternatives

- **Erase the clause and the bounds check in `-prod`.** Rejected: a wrong call to
  a safe function would read out of bounds.
- **Slice first.** `a := x[..n]` followed by `for i in 0 .. a.len` already reads
  `a[i]` without a check, and the slice checks `n`. It covers only the array that
  names the loop bound: with a second slice `b := y[..n]`, `b[i]` stays checked.
- **An attribute that drops checks.** `@[direct_array_access]` already does this,
  without any proof.
- **Range types.** `type Percent = int in 0..100` (see also RFC 014) has constant
  bounds, so it cannot express `n <= a.len`.

# Not in this RFC

- Functions with a `modifies` clause.
- Stores such as `a[i] = v`, and `mut` arrays, which contracts do not accept yet.
- Index arithmetic, other loop forms, and a single `a[i]` outside a loop.
- Integer types other than `int`.

# Acceptance

- The implementation PR shows the generated C of `mismatches` before and after,
  in a normal and in a `-prod` build.
- In `-prod` a used clause keeps its entry check and an unused one is erased.
- A violated used clause panics at entry in both builds.
- Code without `requires` clauses generates identical C.
- Tests show that the check stays for `a[i + 1]`, `for i := 0; i < n; i++`, an
  array no clause names, a clause under `||`, a loop in a function literal, and a
  function that takes `&n` or `&a`.
- A function with `modifies` and `@[assert_continues]` keeps its checks.
- `-force-bounds-checking` and `-checked-unsafe` keep all checks.
- The compiler's instruction count is measured as described in `vself_speed.md`
  and does not regress.
- Existing tests pass unchanged.
