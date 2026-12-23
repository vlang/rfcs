- Topic Name: `async-combinators`
- Start Date: 2026-12-23
- RFC PR: [vlang/rfcs#TBD](https://github.com/vlang/rfcs/pull/TBD)
- V Issue: [vlang/v#35814](https://github.com/vlang/v/issues/35814)

# Summary

Add result-racing and data-parallel combinators to `vlib/x/async`:

- `race` / `race_ok`
- `all`
- `par_map`
- `par_for_chunks_mut`
- context-aware variants of each

Cancellation is cooperative, and every started child is joined before the
call returns.

# Motivation

`vlib/x/async` already provides `Group`, `Task`, `Pool`, `with_timeout`,
periodic jobs and contexts. It has no way to:

- take the first result of several alternative computations,
- take the first success while remembering errors,
- wait for all results in submission order,
- apply a function over a slice with bounded parallelism,
- visit disjoint mutable chunks of a slice in parallel.

Applications hand-roll these with `spawn`, `chan`, `select`, `sync.WaitGroup`
and cancellation checks. The hand-rolled versions tend to leak tasks on the
error path, drop the first error, or block a worker after the caller stops
consuming results. These combinators make the safe version the short one.

RFC 004 established structured concurrency in V and `x.async` implements its
spirit. This RFC extends that layer with the result combinators that RFC 004
did not cover.

# Guide-level explanation

## Race alternatives

```v
import context
import time
import x.async

fn main() {
	winner := async.race[string](
		fn (mut ctx context.Context) !string {
			time.sleep(20 * time.millisecond)
			return 'slow'
		},
		fn (mut ctx context.Context) !string {
			time.sleep(5 * time.millisecond)
			return 'fast'
		},
	)!
	println(winner) // fast
}
```

`race` returns as soon as any task publishes a value or an error, then cancels
the siblings. Use `race_ok` when errors from one alternative should not end the
race:

```v
best := async.race_ok[string](
	fn (mut ctx context.Context) !string { return error('east is down') },
	fn (mut ctx context.Context) !string { return 'eu' },
)!
assert best == 'eu'
```

## Wait for all

```v
values := async.all[int](
	fn (mut ctx context.Context) !int { return 1 },
	fn (mut ctx context.Context) !int { return 2 },
)!
assert values == [1, 2] // submission order, not completion order
```

## Data parallelism

```v
squares := async.par_map[int, int]([1, 2, 3, 4], 2, fn (mut ctx context.Context, n int) !int {
	return n * n
})!
assert squares == [1, 4, 9, 16]
```

```v
mut values := []int{len: 8}
async.par_for_chunks_mut[int](mut values, 4, fn (mut chunk []int, start int) ! {
	for i in 0 .. chunk.len {
		chunk[i] = start + i
	}
})!
assert values == [0, 1, 2, 3, 4, 5, 6, 7]
```

## Cancellation is cooperative

A task that ignores `ctx.done()` keeps running, and the combinator waits for
it before returning. This matches `Group` and `Pool`: V does not force-kill
threads.

# Reference-level explanation

## API

```v
pub fn race[T](tasks ...fn (mut context.Context) !T) !T
pub fn race_with_context[T](parent context.Context, tasks ...fn (mut context.Context) !T) !T
pub fn race_ok[T](tasks ...fn (mut context.Context) !T) !T
pub fn race_ok_with_context[T](parent context.Context, tasks ...fn (mut context.Context) !T) !T
pub fn all[T](tasks ...fn (mut context.Context) !T) ![]T
pub fn all_with_context[T](parent context.Context, tasks ...fn (mut context.Context) !T) ![]T
pub fn par_map[T, U](items []T, workers int, f fn (mut context.Context, T) !U) ![]U
pub fn par_map_with_context[T, U](parent context.Context, items []T, workers int, f fn (mut context.Context, T) !U) ![]U
pub fn par_for_chunks_mut[T](mut items []T, workers int, f fn (mut []T, int) !) !
```

## Shared semantics

1. Each call derives a cancelable context from `parent` (or
   `context.background()`).
2. If the parent is already canceled, the call returns the parent error without
   spawning anything. `all` with an empty task list also reports the parent
   error.
3. Cancellation is cooperative. The shared context is canceled when the
   deciding result arrives (or on the first error, depending on the function).
4. Every started child is joined with a `sync.WaitGroup` before the call
   returns. A child that ignores cancellation delays the return but is never
   leaked.
5. Result channels are buffered to the number of tasks, so a worker never
   blocks after the caller stops consuming.
6. Nil task functions are rejected with `async: job function is nil`.
7. `race` and `race_ok` reject an empty task list; `all` returns an empty
   slice.
8. Scheduling is nondeterministic. Tests must synchronize explicitly; these
   APIs make no ordering promise beyond the ones documented below.

## Per-function behavior

- `race`: the first published result wins, whether it is a value or an error.
  Siblings are canceled and joined, then the winning result is returned.
- `race_ok`: a task error does not cancel siblings. The first success wins,
  cancels and joins the rest. If every task fails, the first observed error is
  returned after joining.
- `all`: returns every result in submission order. The first observed error
  cancels siblings and is returned after joining. An empty list succeeds with
  an empty result.
- `par_map`: runs at most `workers` calls at once, returns results in item
  order, and cancels on the first error. `workers` must be positive;
  `workers > items.len` is clamped. An empty item list succeeds.
- `par_for_chunks_mut`: splits `items` into at most `workers` chunks with sizes
  differing by at most one. Every element is in exactly one chunk. `f`
  receives the chunk and its start offset. Every chunk runs to completion even
  after an error; the first observed error is returned after joining.
  `workers` must be positive.

## Implementation notes

- Task lists use the underlying function type
  `fn (mut context.Context) !T` instead of `TaskFn[T]`: V 0.5.2 miscompiles an
  array of a generic type alias read inside a generic function. `TaskFn[T]`
  still converts at call sites. The underlying compiler bug should be fixed
  separately.
- `par_for_chunks_mut` takes a disjoint mutable view with `unsafe`, justified
  by the chunk arithmetic. The unsafe use stays inside vlib.
- The module continues to depend only on `context`, `sync`, `time` and
  `spawn`.

# Drawbacks

- More public API in an experimental module, with naming that overlaps
  `Group`/`Pool`.
- Variadic generic function types are awkward to pass around as arrays.
- `par_for_chunks_mut` has no context, so an error cannot request early
  cancellation; all chunks finish by design.
- Racing is nondeterministic, so tests need handshakes rather than timing.
- Cooperative cancellation means a badly behaved task can delay the caller
  indefinitely.

# Rationale and alternatives

- **Compose `Group` instead of new primitives**: `Group` propagates the first
  error and cancels siblings, but it cannot express "first result wins" or
  "first success wins", and it has no ordering or parallel mapping.
- **Put `par_*` in a new `x/parallel` module**: possible, but they share
  cancellation, contexts and error policy with `x.async`, and splitting would
  duplicate helpers.
- **Use raw `select` at call sites**: this is exactly the error-prone code the
  combinators replace.
- **Do nothing**: applications keep reimplementing leak-prone races.

# Prior art

- **Blood** `std.tasks`: `race`, `race_ok`, `all`, `par_map`,
  `par_for_chunks_mut`, with deterministic and simulated-clock test modes.
- **Go** `golang.org/x/sync/errgroup`: first error cancels a group.
- **Rust** `rayon` (`par_iter`, `map`, chunks) and `crossbeam`.
- **Kotlin** coroutines (`async`, `await`, `select`) and Java's structured
  concurrency (StructuredTaskScope).
- **Swift** task groups (`withTaskGroup`, `next()`).

# Unresolved questions

1. Naming: `race`/`race_ok`/`all` match Blood; are `first`/`join_all` clearer?
2. Should `par_for_chunks_mut` receive a context and support fail-fast chunk
   cancellation?
3. Should `all` aggregate every error (`[]IError`) instead of returning the
   first?
4. Do the `par_*` helpers belong in `x.async` or in a separate `x/parallel`?
5. Should empty-input behavior be uniform (all three succeed with an empty
   result, or all three reject)?
6. Should there be `Group` methods for these instead of free functions?
7. How should the `TaskFn[T]` array compiler bug be tracked (separate issue)?

# Future possibilities

- A deterministic executor and simulated clock for reproducible concurrency
  tests.
- `race` with a timeout, and racing a dynamic `[]TaskFn[T]` once the compiler
  bug is fixed.
- Work-stealing `par_map_dynamic`.
- Cancellation tokens shared with the `context` module.
- Integration with `vlib/quick`: a failing random action sequence can be
  shrunk with the tape from the `quick` shrinking RFC.
