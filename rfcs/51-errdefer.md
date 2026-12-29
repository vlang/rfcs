- Topic Name: `errdefer`
- Start Date: 2026-12-23
- RFC PR: [vlang/rfcs#51](https://github.com/vlang/rfcs/pull/51)
- V Issue: [vlang/v#35851](https://github.com/vlang/v/issues/35851)

# Summary

Add `errdefer`, a scope-exit hook that runs only when the scope exits with an
error. It mirrors `defer` in syntax and scope, and shares its LIFO order.

# Motivation

Error paths need cleanup that success paths do not: roll back a transaction,
unlock a mutex, remove a half-written file, release a partially initialized
resource. Today V programmers either write `defer` and pay the cleanup on
success too (which is sometimes wrong), or duplicate the cleanup in every error
branch:

```v
mut f := os.create(path)!
// Runs on success as well; removing the file there would be wrong.
// defer { os.rm(path) or {} }
f.write(data) or {
	os.rm(path) or {}
	f.close()
	return err
}
f.close()!
```

`errdefer` puts that cleanup in one place and runs it exactly on the error
paths, including `!` propagation and `or` blocks.

# Guide-level explanation

```v
fn write_atomic(path string, data []u8) ! {
	mut f := os.create(path)!
	errdefer { os.rm(path) or {} }
	f.write(data)!
	f.close()!
}
```

On success the file stays. On any failure inside the function, the partial
file is removed.

`defer` and `errdefer` share one LIFO stack:

```v
fn order() ! {
	defer { println('defer 1') }
	errdefer { println('errdefer 1') }
	defer { println('defer 2') }
	errdefer { println('errdefer 2') }
	return error('boom')
}
// prints: errdefer 2, defer 2, errdefer 1, defer 1
```

On a successful return, only the `defer`s run: `defer 2, defer 1`.

# Reference-level explanation

- **Grammar**: `errdefer` takes a block (`errdefer { ... }`), like `defer`.
- **Scope**: block-scoped like `defer`. An error exit from a block runs that
  block's pending errdefers; as the error propagates, each enclosing scope runs
  its own.
- **Trigger**: every scope exit with a Result error: `return err` from a `!T`
  function, `!` propagation, `or { return err }`, and the implicit return of a
  failed result. Options do not participate: `?` propagation of `none` and an
  explicit `return none` from a `?T` function are absence, not error, and do
  not run errdefers. (The earlier draft listed `?` propagation as a trigger;
  that was corrected after review — `?` on a Result is deprecated in favor of
  `!`, so `?` only ever propagates `none`.)
- **Order**: one stack for both kinds, strictly reverse registration. On an
  error exit both kinds run; on success only `defer`s run.
- **Non-triggers**: a successful return, `panic`, `exit`, `break`/`continue`,
  and any `?T` exit (`?` propagation or `return none`), none of which are
  error exits.
- **Restrictions**: the same as `defer` for what the body may do (no returning
  from the enclosing function, no `!`/`?` propagation that would leave the
  cleanup).
- **Codegen**: an error-exit flag per scope, or emitting the cleanup only on
  the error edges. The observable semantics are the same; the flag approach
  avoids duplicating cleanup code.
- **Ownership/autofree**: errdefer bodies participate in cleanup analysis like
  defer bodies.

# Backend and tool support

The initial prototype targets the default C backend, matching V's `defer`
syntax (`errdefer { ... }` and `defer(fn)`-style modes are separate questions).
FastC rejects `errdefer` with an explicit "use the C backend" diagnostic until
it can check error exits. Comptime evaluation (`v.eval`) runs errdefers on `!T` error returns and skips
them on success and on `?T` `none` exits; ownership/autofree analysis and
`v verify` do not model conditional cleanup yet. Those are part of the
acceptance work rather than changes to the language semantics. The current
prototype conflates the two optional kinds through the shared
`cur_fn_ret_is_optional` flag, so gating errdefers on Result error exits only
is required acceptance work, not an optional refinement.

# Drawbacks

- New syntax in a language that values a small surface.
- The interleaving rule with `defer` must be exactly specified or it becomes a
  source of surprises.
- Error exits pass through several compiler layers (`!`, `or`, generated
  returns), so the implementation has more edges than `defer`.
- A cleanup body that itself fails needs an answer (mirror `defer`'s rules).

# Rationale and alternatives

- **`defer` plus a success flag**: correct, but every cleanup needs a flag and
  a guard, and it is easy to forget.
- **Manual cleanup in each error branch**: duplicates code and misses paths.
- **Only `or` blocks**: covers one error site at a time.
- **Do nothing**: keeps V smaller, but error-path cleanup stays manual.

Zig has had `errdefer` for years and it is one of its most used cleanup
features, which is strong evidence that the concept carries its weight.

# Prior art

- **Zig**: `errdefer`, with the same LIFO interleaving as `defer`.
- **Rust**: `?` plus `Drop`; explicit rollback is manual.
- **Go**: `defer` only, unconditional.
- **Swift**: `defer` only, unconditional.
- **D**: `scope(exit)` / `scope(failure)`; `scope(failure)` is the same idea.

# Unresolved questions

1. Strict LIFO across both kinds, or all errdefers before all defers?
2. Block-scoped (like V defer) or function-scoped?
3. Can an errdefer body itself propagate an error?
4. Does it run on panic?
5. How does it interact with `-ownership` / autofree cleanup?
6. Name: `errdefer` vs `defer error` vs `catchdefer`?
7. Is a success-only counterpart ever wanted?
8. (Resolved by this revision) Does `none` trigger? No: `?` propagation and
   explicit `return none` do not run errdefers; only Result error exits do.

# Future possibilities

- `errdefer` in `match` and `or` arms.
- A general `defer` mode syntax if more variants appear.
- Cleanup combinators for common patterns (rollback, unlock, remove).
