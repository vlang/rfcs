- Topic Name: implicit-contexts
- Start Date: 2026-10-26
- RFC PR: [vlang/rfcs#36](https://github.com/vlang/rfcs/pull/36)
- V Issue: [vlang/v#32067](https://github.com/vlang/v/issues/32067)
- Revised: 2027-01-02, [vlang/rfcs#59](https://github.com/vlang/rfcs/pull/59):
  settles transport, arena lifetime, retention, threads and the context types for v1.

# Summary

Add an implicit `context` to V. Every function can read it, calls forward
it without any annotation, and a `with` block overrides one of its fields
for a region. Leaving the region restores the enclosing value.

```v ignore
// Proposed syntax.
fn consume() []int {
	return [1, 2, 3] // allocated with context.allocator
}

fn helper() []int {
	return consume() // forwards the caller's context, no annotation
}

fn run(a arena.Allocator) {
	with a {
		values := helper() // consume() allocates in a
		println(values)
	}
	// the enclosing allocator is selected again
}
```

A single call can be overridden too:

```v ignore
config := read_config[allocator: a]('conf.json')!
```

The first use case is the one of the roadmap: allocation contexts. An
array built under one allocator keeps growing in that allocator, even
after the region was left.

All code blocks that use `with`, `context`, a per-call override or
`@[contextless]` show proposed syntax.

# Motivation

- The [roadmap](https://github.com/vlang/v/blob/master/ROADMAP.md) lists
  "Contexts that are passed implicitly (e.g. for custom
  allocation/memory management)" for V 0.6 as an unchecked item.
- V already has the runtime half. Module
  [`arena`](https://github.com/vlang/v/blob/master/vlib/arena/README.md)
  selects an allocator per thread with `push()` and `pop()`, and all
  implicit V allocations below it follow the selection. What is missing
  is a scoped construct that always restores the selection, one name for
  reading it, and a place for values other than the allocator.
- An array that outlives a nested arena region is unsafe to grow in it:
  the new buffer comes from the inner arena, and dangles after its
  `reset()`. The arena README has to ask users to reserve capacity
  before `push()`. This is one of the problems that stopped the first
  implementation, [vlang/v#35473](https://github.com/vlang/v/pull/35473).
- [`@[allocator]`](https://github.com/vlang/v/blob/master/doc/allocator-contexts.md)
  makes the allocator an explicit, mandatory parameter. Every helper
  between the choice and the allocation must be annotated. That is right
  for strict programs, and too much for the rest.
- `vlib/v/profiler/context.v` has its own thread-local context with
  `push_allocator` and `pop_allocator`. Only code that calls
  `profiler.alloc` takes part in it.

# Guide-level explanation

## What the context is

`context` is a value that belongs to the current thread. Every function
can read it, and every call sees the value that its caller had. Adding an
ordinary helper between an override and an allocation changes nothing.
This is the central property of the Jai and Odin model.

| Area | Behavior |
|------|----------|
| Availability | Every function observes a valid context. |
| Propagation | Callees see the caller's context unless it is overridden. |
| Overrides | `with` for a region, `f[field: value]()` for one call. |
| Allocation | Implicit allocations use `context.allocator`. |
| Growth | An array grows in the allocator that owns its buffer. |
| Lifetime | Leaving a region releases nothing. |
| Threads | A new thread starts with the default allocators. |

`context` is not a keyword. A variable, parameter or import with that name
shadows it, so code that uses `import context` or has a local named
`context` keeps its meaning.

## The Context value

There is one definition, in `builtin`:

```v ignore
// ImplicitContext is the type of `context`.
pub struct ImplicitContext {
pub:
	allocator      ContextAllocator // serves implicit allocations
	temp_allocator ContextAllocator // for short-lived data, chosen explicitly
	logger         ContextLogger
}

// ContextAllocator is a copyable handle of an arena or of the heap.
@[noinit]
pub struct ContextAllocator {
	handle voidptr // nil: V's ordinary heap
}

// ContextLogger is a copyable pair of a function and its user data.
pub struct ContextLogger {
pub:
	log_fn fn (data voidptr, message string) = unsafe { nil } // nil: eprintln
	data   voidptr
}

// log writes message with the selected logger.
pub fn (l ContextLogger) log(message string) { ... }
```

- `ContextAllocator` is the existing `arena.Allocator`, moved to `builtin`
  with its methods. `pub type Allocator = ContextAllocator` stays in
  module `arena`, so `arena.heap_allocator()`, `storage.allocator()` and
  `arena.current_allocator()` are the ways to get one. As the struct is
  `@[noinit]`, `builtin` also gets a low-level constructor from a handle,
  which module `arena` uses.
- The names are longer than `Context`, `Allocator` and `Logger`, because a
  `main` module cannot declare a struct that has the name of a `builtin`
  one, and many programs, such as most veb apps, declare `struct Context`.
- The zero value is the default context: both allocators are the heap,
  and the logger writes to stderr. No setup is needed before `main`, in
  initializers, or on a thread that V did not create.
- The fields can only be changed with an override. `context` cannot be
  assigned to, and no mutable reference to it can be taken.
- v1 has arenas and the heap only. Allocators with user-defined functions
  are left for later: `free()` and growth would have to find the owner of
  any pointer, which the runtime can do only for arenas.

The context types are non-owning. They have no string, array, map,
interface or sum type fields, and **must not declare a method named
`free`**: such a method is taken for a destructor, and that, not the
fields, is what broke the generated `ContextAllocator__free` calls in
vlang/v#35473. Use another name, such as `release`, or a plain function.

## Supplying a context for a region

`with` evaluates its expression once, overrides one field of `context`
until the end of the block, and then restores the previous value. The
type of the expression selects the field:

- `ContextAllocator` (or `arena.Allocator`) sets `allocator`.
- `ContextLogger` sets `logger`.
- Any other type is a compile error.

```v ignore
with storage.allocator() {
	// both calls allocate in storage:
	cfg := read_config('conf.json')!
	out := render_scene(scene)!
	show(cfg, out)
}
```

Blocks nest. The innermost one of a field wins, as a local variable
shadows an outer one:

```v ignore
with outer.allocator() {
	with logger {
		for i in 0 .. runs {
			with per_run.allocator() {
				run_seed(i) // per_run and logger
			}
			per_run.reset()
		}
	}
	// outer, and the previous logger
}
```

The previous value is restored however the block is left: at its end, by
`return`, `break`, `continue` or error propagation with `!` and `?`, and
when a panic unwinds the block to a `recover()`. A returned
expression is evaluated before that, so it still uses the override.
`defer` blocks registered in the `with` block run before the restore;
`defer(fn)` blocks run at the end of the function, with the context that
is current there.

`with` is a contextual keyword. It starts a block only at the beginning of
a statement, when an identifier follows on the same line. Existing
names, like the parameter of `string.replace(rep string, with string)` or
a method `with()`, remain valid.

`temp_allocator` has the same type as `allocator`, so `with` cannot set
it. Use a per-call override for that. To allocate temporary data, select
it as the allocator:

```v ignore
with context.temp_allocator {
	scratch := build_index(data)
	report(scratch)
}
```

## Overriding one call

Brackets with field names override the context of a single call:

```v ignore
config := read_config[allocator: a]('conf.json')!
run_pass[temp_allocator: scratch, logger: l](mut state)
```

The override expressions and the arguments are evaluated first, in the
caller's context. The override then lasts until the call returns. It works
for functions, methods and function values. It is not allowed on the call
of a `spawn` or `go`.

## Memory and lifetimes

A `with` block selects an allocator. It does not manage memory:

- **Leaving the block releases nothing.** Values allocated in an arena
  stay valid until its `reset()` or `free()`.
- **`reset()` and `free()` stay explicit, bulk and unconditional.** They
  invalidate everything in the arena. Live values do not keep it alive.
  As today, both panic while the arena is still selected.
- **The caller keeps the arena alive**, for as long as its handles and
  values are used. Clone values that must outlive it.
- **An open temporary scope owns what grows in it.** An array of an arena
  that grows between `temp_begin()` and `temp_end()` of that arena gets its
  new buffer in the scope, and dangles after `temp_end()`. Reserve its
  capacity before the scope, end the scope with `temp_keep()`, or push to a
  `.clone()` made in another allocator.

An existing array grows where it is:

```v ignore
import arena

fn first_squares() []int {
	return [0, 1, 4] // in context.allocator
}

fn helper() []int {
	return first_squares()
}

fn main() {
	mut a := arena.new()
	defer { a.free() }
	mut on_heap := [1, 2]
	mut values := []int{}
	with a.allocator() {
		values = helper()
		on_heap << 3
		assert !a.owns(on_heap.data) // a heap array stays on the heap
	}
	values << [9, 16, 25, 36]
	assert a.owns(values.data) // grown in a, after the block was left
	others := helper()
	assert !a.owns(others.data) // new storage uses the enclosing allocator
}
```

## Threads

`spawn`, and `go` on a native thread, start the new thread with:

- the default `allocator` and `temp_allocator`, which is the heap that
  lives as long as the process;
- a copy of the other fields, in v1 the `logger`, taken when `spawn` is
  executed. Later overrides on either side are not shared. What
  `logger.data` points to must be safe to use from both threads.

The parent's allocator is not copied, because an arena can be active on
one thread at a time only. There is no compile error either: the `with` is
often in a caller, and whether a handle is an arena is known only at run
time. A worker that wants an arena gets an ordinary argument:

```v ignore
fn worker(allocator arena.Allocator, job Job) {
	with allocator {
		process(job)
	}
}

spawn worker(job_arena.allocator(), job)
```

Selecting an arena that is active on another thread panics, as today. Wait
for the workers before the arena is reset or freed.

## Entry points and foreign code

- `main`, tests and initializers start with the default context.
- `@[contextless]` on a function runs its body with the default context
  and restores the caller's afterwards. It does not change the signature,
  the type or the calling convention of the function.
- A V function that foreign code calls, as a callback or through
  `@[export]`, sees the context of the thread it runs on. That is the
  default on a foreign thread. On a V thread, for example in a `qsort`
  comparison, it is the one of the code that called C. Mark the function
  `@[contextless]` if it must not see it.

## What does not change

- Function signatures, function types and the C ABI.
- Programs that use none of the new constructs, except for the growth rule
  of arrays in programs that already use arenas.
- `@[allocator]` and `-explicit-alloc` (see below).
- veb. Its `ctx` is an ordinary parameter that the compiler adds to
  handlers. It holds the strings, arrays and maps of one request, so it
  cannot become a field of a non-owning `ImplicitContext`. Replacing that
  special case is out of scope.
- `context.Context` of module `context`, which carries deadlines and
  cancellation and is passed explicitly.

# Reference-level explanation

## Transport

The context lives in per-thread storage. Nothing is passed as an argument.

- `allocator` has no slot of its own. Reading it returns the selection of
  the arena runtime, the thread-local `g_arena_top` in
  `vlib/builtin/arena_notd_no_builtin_arena.c.v`, as
  `arena.current_allocator()` does. `with`, `Arena.push()`,
  `Allocator.run()` and `@[allocator]` therefore always agree.
- The other fields are in one thread-local variable of `builtin`, which is
  zero-initialized.

| Operation | Cost |
|-----------|------|
| call, function value | none |
| read of `context.field` | one thread-local read |
| `with`, per-call override, `@[contextless]` | save and set, then restore on each exit path |
| `spawn` | copy of the logger into the thread's arguments |
| allocation | as today: one atomic check until the first arena exists, then a thread-local read |

Since nothing is passed, function values, interface methods and closures
need no special rule: they observe the context of their invocation, not of
their creation. A closure that needs the earlier allocator captures the
handle and uses `with` in its body.

## Lowering

`with a { body }` for an allocator becomes the existing scope operation of
the arena runtime:

```v ignore
{
	selection := unsafe { a.enter() }
	defer { unsafe { selection.leave() } }
	// body
}
```

V's `defer` belongs to the enclosing block, and covers early exits,
error propagation and panic unwinding. Without a `recover()` in the
program a panic ends it, and there is nothing to restore. For the logger
the lowering saves and sets the thread-local field instead. The same
lowering serves a per-call override, around the call, and a
`@[contextless]` body.

The checks of `enter` and `leave` remain. Selecting an arena that is active
on another thread, or leaving the block with an arena that was pushed in it
and not popped, panics. This also holds for the body of a
`@[contextless]` function.

`@[contextless]` is allowed on functions and methods, including generic
ones, and not on types, operators, closures or interface methods. It cannot
be combined with `@[allocator]`.

## Allocation contract

New storage uses `context.allocator`: array and map creation, strings,
string builders, `&T{}`, closures, and everything else that reaches V's
allocation functions, including inside vlib. This is what an active arena
does today.

**Growing an array uses the allocator that owns its buffer.** This is for
all operations which replace the buffer of an existing array: `<<`,
`insert`, `prepend`, `ensure_cap`, `grow_cap`, and the first append,
insertion or removal on a slice, which gives it its own buffer.
`strings.Builder` is an array, and follows the same rule.

| Current buffer | New buffer |
|----------------|------------|
| none (`[]T{}` without `len` or `cap`) | `context.allocator` |
| in a live arena | the same arena |
| on the heap | the heap, also inside `with` |
| not managed by the array, e.g. a view of a fixed array | `context.allocator` |

Retention begins with the first buffer, so an array that is declared empty
belongs to the allocator of its first push.

The owner is found from the address of the buffer, with the lock-free
registry lookup that `free()` already uses (`arena_owner(ptr)`). The buffer
header stores no owner: that would cost 16 bytes for each array buffer of
every V program, because the header is padded to keep the data aligned.
There is one lookup per growth, not per push, and none before the program
creates its first arena. Allocating an uninitialized buffer in the owning
arena, or on the heap while an arena is selected, needs a new function in
`builtin`, next to `v_arena_calloc_in`.

Growth in an arena is allowed when the arena is inactive, or on the
allocator stack of the current thread. Otherwise it panics, as
`v_arena_calloc_in` does today:

```text
arena: allocation in an arena active on another thread or being modified
```

Two threads must not grow arrays of one inactive arena at the same time
either, even if each has its own array: the bump allocator is shared, and
the second thread gets this panic when the two allocations overlap. So a
thread that will grow an array from an arena which other threads use clones
it first. Users synchronize `reset()` and `free()` with all threads that use
the arena.

An arena with an open temporary scope allocates above the mark of the
innermost one. An array of this arena that grows then, whether the arena is
selected or not, has its buffer in the scope, and `temp_end()` releases it.
The remedies are those in [Memory and lifetimes](#memory-and-lifetimes).

What stays as it is:

- `free()` of arena memory does nothing. The outgrown buffer remains in the
  arena until it is reset.
- `realloc_data` and `v_realloc` of arena memory copy it to the current
  allocator, when it cannot grow in place. Code that calls them relies on
  this, and `test_realloc_copies_arena_memory_out_after_pop` checks it.
- Maps grow in the current allocator. Strings are immutable, and each
  operation creates a new one there. Retention for maps, whose storage is
  several buffers and the cloned keys, can be proposed later.
- The elements of an array are not moved. A string made in an arena and
  pushed to a heap array still points into that arena.
- `-prealloc` builds. Their arenas have no address registry, so arrays grow
  in the current allocator there.
- The garbage collector. Under Boehm GC the heap is the GC heap, and arena
  chunks are scanned.

This changes a shipped rule. Today a growing array takes its new buffer
from the current allocator, as `vlib/arena/README.md` and
`doc/allocator-contexts.md` say. Programs that use arenas see four
differences:

- An array that was built in an arena and grows after `pop()` leaves the
  arena today, and will stay in it. Code that relies on the move has to call
  `.clone()` after `pop()`.
- Threads that each grow their own array, all built in one popped arena,
  work today, because the new buffers come from the heap. They will panic,
  depending on timing. Each thread has to clone its array first, or use an
  arena of its own.
- A heap array that grows while an arena is selected moves into the arena
  today, and dangles after `reset()`. It will stay on the heap. This removes
  a bug, but with `-gc none` the outgrown buffers are on the heap too, where
  `reset()` no longer reclaims them. Reserving the capacity avoids them.
- An array of a popped arena that grows while a temporary scope of the arena
  is open gets a heap buffer today, which survives `temp_end()`. It will be
  in the scope, and dangle after it.

Both documents are updated together with the implementation.

Acceptance test (required), as in the example in
[Memory and lifetimes](#memory-and-lifetimes):

1. Select arena A with `with`.
2. Call a helper that calls another helper, without annotations.
3. The inner helper creates an array that has a buffer, such as a
   non-empty literal or `[]int{cap: 2}`. The buffer is in A.
4. Leave the block.
5. New allocations use the enclosing allocator, while growing the array
   keeps it in A, also when another arena is selected by then.
6. `A.free()` releases all of it.

## `@[allocator]` and `-explicit-alloc`

Both were added to V after 0.5.3, by
[vlang/v#33452](https://github.com/vlang/v/issues/33452), and keep their
meaning:

- `@[allocator]` adds an ordinary first parameter. A call without it, from
  a function that has none to forward, is a compile error.
- The implicit context never satisfies such a call, whether it is the
  default one or was set by `with`. Pass it on explicitly:
  `make_values(context.allocator, 4)`.
- It does not satisfy `-explicit-alloc` either. Allocating application
  functions must still be annotated.
- Inside an annotated body `context.allocator` is the allocator that was
  passed, because the body selects it for its implicit allocations.

Use `@[allocator]` when a missing choice should be an error, and `with`
when the default is fine.

## Coroutines

With `-use-coroutines`, a detached `go` may run as a coroutine, which
shares the thread, and with it the thread-local state, with other
coroutines. The C backend has a gate for this: programs that use scoped
arenas or `recover()` run detached `go` calls on native threads
(`allows_coroutine_spawns` in `vlib/v/gen/c/cleanc.v`). The gate is
extended to programs that use `with`, a per-call override or
`@[contextless]`. No rule about yielding inside `with` is needed.

## Supported builds

`context`, `with`, per-call overrides and `@[contextless]` are supported
where allocator contexts are: the C backend with `-gc none` or Boehm GC.
Other backends, `-prealloc`, `-gc vgc`, `-d no_builtin_arena`, and the
ownership, autofree, profiling, call tracing and coverage modes report a
compile error instead of allocating elsewhere. Support for the ownership
modes can follow, as the context types need no destructors.

## Implementation notes

- **Parser**: the `with` block, and `name:` inside call brackets.
- **Checker**: resolves `context` when nothing else has that name, selects
  the field of `with` by type, and rejects everything else. No call is
  rewritten, so the parallel checker is not affected.
- **Transformer**: lowers the constructs to saves, `defer` and restores.
- **C backend**: the thread-local variable, the copy for `spawn`, and the
  coroutine gate.
- **builtin**: the types, and the retained growth of arrays.
- **vfmt**: keeps the source form of the new syntax.

Sample messages:

```text
error: `with` expects an `arena.Allocator` or a `ContextLogger`, not `int`
error: `context` cannot be modified; use `with` or a per-call override
error: a context override cannot be used with `spawn`; pass an argument
```

# Drawbacks

- Not every input of a call appears at the call site. V's culture is
  explicit. Scoped overrides, per-call overrides and `@[allocator]` limit
  this cost, but do not remove it.
- The context is per-thread state. The type system does not see it, a
  function cannot declare which fields it reads, and a new thread starts
  without the parent's allocator.
- Each override saves and restores state on all exit paths, and each read
  of a field is a thread-local access, which is slower than a register or
  an argument on some platforms and in shared libraries.
- The lifetime of an arena is not checked. A value that is used after
  `reset()` is a bug that the compiler does not report. Retention makes one
  case more likely: an array that left the arena when it grew before, now
  stays in it, or in its open temporary scope.
- Growing an array can now touch an arena that the code around it does not
  select. Threads that grow different arrays of one inactive arena panic
  depending on timing, which tests can miss.
- One more contextual keyword.

# Rationale and alternatives

## Per-thread slot or hidden argument

The first version of this RFC passed a hidden pointer to `Context` with
each call, as Jai and Odin do. A per-thread slot is better for V:

- The arena runtime already has the slot, and the allocation functions read
  it. An argument would be a second copy that has to be kept in step.
- A hidden argument changes the ABI of each function. Function values would
  need two kinds of types or adapters, as exported functions and C callbacks
  cannot receive it.
- It adds an argument to every call, also in programs that never use it.

The price is the thread-local access and the save and restore described
above, and that coroutines need the gate.

## Declared context parameters

`fn f[ctx &Allocator](...)`, filled in by type from enclosing declarations,
as in Kotlin. This does not forward through unannotated helpers, which is
the goal here. `@[allocator]` covers the declared case for allocators.
General typed implicit parameters can be proposed separately.

## Magic parameter names or attributes

The compiler could fill in any parameter named `ctx`, or one marked
`@[context]`. Both need a declaration in each helper. The first also gives
a meaning to the spelling of a name, so that a rename changes behavior.

## A library construct only

`arena` with `push()`, `pop()` and `Allocator.run()` is this option, and
stays available. It has no block syntax that restores the selection on each
exit, and no common place for other fields.

## Ending the arena with the block, or counting references

`with` could release its arena at the end, but then no value could leave
the block. Values could also keep their arena alive with a reference count.
Arena values are not freed one by one, so the count would never reach zero,
and the arena could never be reused. This would also give up the bulk
release that arenas exist for.

## Doing nothing

The roadmap item stays open, and libraries keep their own thread-local
contexts.

|                          | This RFC          | Hidden argument    | Declared parameters | Library only |
|--------------------------|-------------------|--------------------|---------------------|--------------|
| Unannotated helpers      | yes               | yes                | no                  | yes          |
| Function types and ABI   | unchanged         | changed            | new kind            | unchanged    |
| Cost of a call           | none              | one argument       | the arguments       | none         |
| Cost of a read           | thread-local read | load               | none                | thread-local read |
| Cost of an override      | save and restore  | copy of the struct | none                | save and restore |
| New threads              | default allocators, copied logger | explicit choice | explicit | default allocator |
| New syntax               | `with`, `f[x: v]` | `with`, `f[x: v]`  | `with`, `[ctx T]`   | none         |

# Prior art

- **Jai** passes an implicit context pointer with an allocator, a logger
  and more; changes affect the code called from there. This RFC has the
  same visible behavior, with a different transport.
- **Odin** has an implicit `context` in every scope, which is passed by
  pointer to procedures with the Odin calling convention. That convention
  is a part of the procedure type, which V avoids. `new` and `make` use the
  allocator of the context, while a dynamic array keeps its allocator for
  growth and `delete`. V has the same rule for growth, but finds the owner
  by address instead of storing it in the array.
- **Kotlin** context parameters are declared, and resolved by type. See the
  alternative above.
- **Scala** implicits and **Haskell** implicit parameters show the risk of
  searching for a value by type or name. Here there is no search: the set
  of fields is fixed.
- **Zig** passes allocators explicitly, which is what `@[allocator]` checks
  in V, with less typing.
- **Go** passes `context.Context` explicitly, as V's module `context` does.

# Unresolved questions

1. The spelling of the block: `with expr { ... }` is proposed.
2. The spelling of the per-call override: `f[allocator: v](...)` is
   proposed, including its combination with generic arguments.
3. Whether comptime reflection should show `@[contextless]` or the fields
   of the context.

# Future possibilities

- Retained growth for maps.
- Allocators with user-defined functions.
- An isolated allocator for each test in the V test runner.
- More fields, if they are plain values that most programs need.
- Typed implicit parameters, as a separate RFC.
