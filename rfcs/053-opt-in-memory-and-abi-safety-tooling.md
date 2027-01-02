- Topic Name: `opt-in-memory-and-abi-safety-tooling`
- Start Date: 2026-12-25
- RFC PR: [vlang/rfcs#53](https://github.com/vlang/rfcs/pull/53)
- V Issue: none yet; the prototype is the pull request
  [vlang/v#36085](https://github.com/vlang/v/pull/36085)

# Summary

Add two opt-in, non-breaking safety features inspired by the H programming language
(`hlangdev/h-lang`):

1. `-strict-arena`, which extends the compiler's existing arena escape warnings to every
   allocation made from an arena, and reports them as errors.
2. `v_abi_layout` and `v_abi_diff`, two read-only `v mcp` tools that report struct layouts for a
   target, and the differences between two targets.

The `memory` field of `v.mod` and the option guard fix from the prototype have landed
([vlang/v#36418](https://github.com/vlang/v/pull/36418),
[vlang/v#36326](https://github.com/vlang/v/pull/36326)) and are not part of this RFC.

# Motivation

**Arenas.** Since [vlang/v#32653](https://github.com/vlang/v/pull/32653) the compiler warns by
default when a value from an arena or a `prealloc` scope is returned, stored in a global, or read
after the memory was released. The check follows allocation epochs inside one function, but it
only records a local that is initialized or assigned *directly* from `malloc`, `malloc_noscan`,
`vcalloc` or `vcalloc_noscan`. These functions all return freed memory, and none gets a warning:

```v
import arena

fn explicit() &u8 {
	mut a := arena.new()
	defer { a.free() }
	p := unsafe { a.allocator().calloc(4) }
	return p
}

fn wrapped() &u8 {
	mut a := arena.new()
	a.push()
	p := unsafe { malloc(4) } // the `unsafe` block hides the call
	a.pop()
	a.free()
	return p
}

fn text(id int) string {
	mut a := arena.new()
	a.push()
	s := 'request ${id}' // allocated from the arena
	a.pop()
	a.free()
	return s
}
```

The last form is the usual way to use an arena, so the default check misses the most common bug.

**ABI.** The layout of a V struct depends on the target: `int` is 8 bytes on 64-bit targets and 4
on 32-bit ones, and the size of strings, arrays, maps and options follows. Seeing a
layout takes a build for each target, and agents that use `v mcp` have no tool for it.

# Guide-level explanation

## `-strict-arena`

With `-strict-arena`, all three functions above are errors:

```text
error: `s` was allocated in a prealloc/arena scope that `arena.Arena.free` invalidated;
clone/copy it before resetting or freeing the scope
```

A copy is only safe when it is made outside the arena. While an arena is pushed, `clone()`
allocates from that same arena, so the time of the copy decides:

```v
import arena

// Rejected by -strict-arena: the clone is made before `pop()`, so it is in the arena too.
fn cloned_inside(id int) string {
	mut a := arena.new()
	a.push()
	s := 'request ${id}'
	kept := s.clone()
	a.pop()
	a.free()
	return kept
}

// Accepted: the clone is made after `pop()` and before `free()`.
fn cloned_outside(id int) string {
	mut a := arena.new()
	a.push()
	s := 'request ${id}'
	a.pop()
	kept := s.clone()
	a.free()
	return kept
}
```

Both compile today. Integers and other values without references can leave an arena freely.
A function that uses its caller's arena may return the memory, because the caller releases it:

```v
import arena

struct Node {
	text string
}

fn add_node(a &arena.Arena, text string) &Node {
	a.push()
	defer { a.pop() }
	return &Node{
		text: text.clone()
	}
}
```

## ABI tools

Given this file, `packet.c.v`:

```v
struct C.timeval {
	tv_sec  i64
	tv_usec i64
}

struct Packet {
	id    i32
	stamp i64
	name  string
	tags  []string
}

struct Sample {
	kind u8
	at   C.timeval
	size int
}
```

`v_abi_layout` is called with a path and a target:

```json
{"path": "packet.c.v", "target": "linux-amd64"}
```

and answers:

```json
{
  "target": "linux-amd64",
  "structs": [
    {"name": "Packet", "complete": true, "size": 88, "align": 8, "fields": [
      {"name": "id", "type": "i32", "offset": 0, "size": 4, "align": 4},
      {"name": "stamp", "type": "i64", "offset": 8, "size": 8, "align": 8},
      {"name": "name", "type": "string", "offset": 16, "size": 24, "align": 8},
      {"name": "tags", "type": "[]string", "offset": 40, "size": 48, "align": 8}
    ]},
    {"name": "Sample", "complete": false, "size": null, "align": null, "fields": [
      {"name": "kind", "type": "u8", "offset": 0, "size": 1, "align": 1},
      {"name": "at", "type": "C.timeval", "offset": null, "size": null, "align": null},
      {"name": "size", "type": "int", "offset": null, "size": 8, "align": 8}
    ]}
  ],
  "exports": [],
  "unresolved": [{"type": "C.timeval", "used_by": "Sample.at"}]
}
```

`v_abi_diff` takes two targets. This request:

```json
{"path": "packet.c.v", "from_target": "linux-amd64", "to_target": "linux-x86",
 "name": "Packet"}
```

returns only what differs:

```json
{
  "from_target": "linux-amd64",
  "to_target": "linux-x86",
  "diffs": [
    {"name": "Packet", "from_size": 88, "to_size": 48, "from_align": 8, "to_align": 4, "fields": [
      {"name": "stamp", "from": {"offset": 8, "size": 8, "align": 8},
       "to": {"offset": 4, "size": 8, "align": 4}},
      {"name": "name", "from": {"offset": 16, "size": 24, "align": 8},
       "to": {"offset": 12, "size": 12, "align": 4}},
      {"name": "tags", "from": {"offset": 40, "size": 48, "align": 8},
       "to": {"offset": 24, "size": 24, "align": 4}}
    ]}
  ],
  "unchanged": [],
  "unresolved": []
}
```

On `linux-arm32`, where `i64` is aligned to 8 bytes, the same struct has size 56, alignment 8, and
offsets 0, 8, 16 and 28.

# Reference-level explanation

## `-strict-arena`

The flag extends the epoch tracker in `vlib/v/types/checker_tail.v` (`track_prealloc_scope_call`,
`warn_prealloc_scope_escape` and the functions around them) instead of adding a second analysis.
Branch joins, loops and messages stay shared.

**Arena identity.** Today an epoch does not record its arena: any `reset()` or `free()` ends the
innermost open epoch, or the last one popped. Releasing `a` can thus report memory of `b`, and
memory of `a` is missed after a second `a.push()` and `a.pop()`. Each epoch gets the arena or
`prealloc` scope it belongs to:

- `reset()` and `free()` end every epoch of that arena, and no other;
- `temp_end()` ends only what was allocated since its mark, and `temp_keep()` ends nothing;
- `temp_begin()` does not route allocations, so on an idle arena `malloc` still uses the heap;
- a release whose arena cannot be identified ends no epoch.

The default check uses these epochs too, since they only correct its results. Its sources and sinks
do not change; everything below applies only with the flag, and then replaces the default rules.

**Sources.** These expressions are tied to an epoch:

- `calloc` or `try_calloc` on an allocator from `a.allocator()`, whether or not `a` is pushed.
  `heap_allocator()` is not a source; `current_allocator()` is when an arena is active;
- any allocation while an arena, an arena selected with `Allocator.enter()`, or a `prealloc_scope`
  is active: interpolated and concatenated strings, arrays, maps, `&T{}`, closures, and `malloc`
  and its variants, also inside an `unsafe` block;
- a call made during that time whose result, or error, can hold a reference, because the callee
  allocates from the same arena.

A value computed from a tied one by assignment, field access, slicing, a cast, or by being placed in
a struct, array or map is tied to the same epoch. String literals without interpolation are static.
Growing an older array or map while an arena is active ties it too.

**Handles.** `Arena`, `Allocator`, `Temp` and `LifetimeToken` values are never tied. Returning them
is the constructor pattern, and creating a lifetime token allocates nothing.

**Sinks.** The default ones are a `return`, a store in a global, and a read after the epoch ended.
Strict mode adds stores into a field or element that outlives the arena, captures by a closure that
escapes the function, and arguments of `spawn`. It checks the value of the expression, not only
named locals: `return 'x ${id}'`, `return malloc(4)` and `global = s.clone()` are covered. Returned
values are evaluated before deferred calls, so with `defer { a.pop() }` they are still in the arena;
a function that returns a copy must call `pop()` first. Returning `error('x ${id}')` and propagating
an error with `!` are returns too.

**Caller-owned arenas.** When the arena is a parameter, or is reached through one, `return` and
stores in fields or elements are only rejected for memory that the function itself resets, frees or
rewinds, also in a `defer`. Reads after the release stay errors.

**Copies.** A copy such as `s.clone()` is an allocation like any other. It is free of the epoch
only when no arena or scope is active at that point, so after `pop()`, and it must run before
`reset()`, `free()` or `temp_end()`. With nested arenas, a copy made after the inner `pop()` is
tied to the outer one. This is the rule documented in `vlib/arena/README.md`.

**Limits.** The analysis looks at one function at a time. It does not see what a callee stores
elsewhere (including the callback of `Allocator.run`), does not track references returned by
`StableArray`, and does not follow `goto`. A `return` inside an `unsafe` block is accepted while the
epoch is live, as it is today. That is the escape hatch for a function that creates an arena and
returns it together with its memory.

**Interaction and cost.** A position gets a warning or an error, never both, and `-W` still turns
the default warnings into errors. Without the flag the only added work is to identify the arena of
each tracked call. Generated code does not change. As with the warnings, the standard library is
not checked.

**Tests.** Fixtures next to `vlib/v/checker/tests/prealloc_scope_escape_warn.vv` cover each source,
sink and accepted form, and two arenas in one function. That fixture keeps its current warnings.

## ABI tools

**Arguments.** `path` is a file or directory and is required, as in `v_check`. `target` defaults to
the host; `v_abi_diff` requires `from_target` and `to_target`. `name` is the exact name
of one struct, and an unknown name is an error. Without it, all structs under `path` are reported.

**Targets.** A target is `<os>-<arch>`, with the names of `-os` and `-arch`. It is resolved by
`pref.target_from` (`vlib/v/pref/pref.v`), so aliases such as `i386` work and unknown names are
errors. There are no generic 32-bit or 64-bit targets, because a pointer width does not define a
layout. Declarations are selected for the requested target (`$if`, `_windows.c.v` and so on), so
`v_abi_diff` resolves the sources once per target, and lists structs that exist for only one.

**Sizes and alignments** come from the compiler, never from a table in the tool:

| Type | linux-amd64 | linux-x86 | linux-arm32 |
| --- | --- | --- | --- |
| `int`, pointers | 8 / 8 | 4 / 4 | 4 / 4 |
| `i64`, `f64` | 8 / 8 | 8 / 4 | 8 / 8 |
| `string` | 24 / 8 | 12 / 4 | 12 / 4 |
| `[]T` | 48 / 8 | 24 / 4 | 24 / 4 |
| `map[K]V` | 8 / 8 | 4 / 4 | 4 / 4 |
| `?i64` | 16 / 8 | 12 / 4 | 16 / 8 |

(size / alignment in bytes; `wasm32` has the values of `arm32`, and 32-bit Windows aligns `i64`
to 8.) Today this information is in several places:

- `pref.Target` has the OS, architecture, ABI and `pointer_bits`, and no alignments.
  `types.set_platform_int_bits` derives the width of `int` from `pointer_bits`.
- `Eval.sizeof_type_layout` in `vlib/v/eval/eval.v`, which serves `sizeof` inside `$comptime(...)`,
  is the most complete model: it knows the target's `int`, strings, arrays, maps, options, results,
  sum types, unions, `@[packed]`, `@[aligned]`, and the 4-byte alignment of `i64` on x86.
- `Transformer.comptime_type_layout` in `vlib/v/transform/monomorphize.v`, which serves
  `$if sizeof(T)` in generic functions, always uses 8-byte pointers and 8-byte aligned `i64`, so it
  is wrong on 32-bit targets.
- `vlib/v/ssa/ssa.v` and `vlib/v/mir/mir.v` have layouts for the native backends.

What is missing: the alignment of 64-bit scalars should be a field of `pref.Target` instead of a
condition in the evaluator, which also gives 8 for 32-bit ARM iOS, where C uses 4. The evaluator
ignores `@[size: N]` and `@[offset: N]`: for `@[size: 64]` on a struct with a `u8` and a `u32` at
offset 16 it gives 8, not 64. The shared model must use `types.StructLayout`
(`vlib/v/types/struct_layout.v`), which has the explicit positions. Field offsets are computed in
`sizeof_type_layout` and not returned. Channels, functions and interfaces are rejected by the check
in front of it (`comptime_check_layout`) and need a layout. This RFC moves that model to one place
that returns size, alignment and field offsets, and makes the tools, `$comptime` and `$if
sizeof(T)` use it.

**Unknown types.** C headers are never parsed, expanded or scanned. A `C.` struct held by value is
unresolved even when it is redeclared in V: the redeclaration can omit fields or use other widths,
as `C.timeval` above does on 32-bit Linux. An empty struct is unresolved too, since its size depends
on the C compiler. Every unresolved type is listed in `unresolved`, and each struct that contains
one, directly or through another struct, has `complete: false`, a `null` size and alignment, and
`null` offsets from that field on. `v_abi_diff` reports such a struct in `unresolved`, never as
unchanged. Pointers to `C.` types have a known size.

**Exports.** `exports` lists the name, C symbol and V signature of each `@[export]` function. The
tools do not describe how arguments are passed in registers or on the stack.

**Tests.** For a fixture with every row of the table, nested, packed and aligned structs, explicit
sizes and offsets, sum types and unions, the test generates C for the target, appends assertions on
`sizeof` and `offsetof`, and compiles it. At least `linux-amd64`, `linux-x86`, and a 32-bit target
that aligns 64-bit integers to 8 (`linux-arm32` or `wasm32`) are required. A target without such a
test is refused.

**Registration.** Both tools are declared in `cmd/tools/vmcp` as read-only, and stay within its
catalog byte budget. `v help mcp` and the `v-mcp` skill are updated with them.

# Drawbacks

- `-strict-arena` has false positives. A call that returns an older reference while an arena is
  active is treated as an arena allocation, and so is every error propagated from one.
- The `spawn` sink also rejects a thread that is waited for before the arena is released, which
  `vlib/arena/README.md` permits.
- A clean strict build is not a proof of memory safety, because calls are not followed.
- Moving the layout model touches the evaluator, generic `$if` and the target definitions, which is
  more work than a model private to the MCP tools.

# Rationale and alternatives

- *Make the default warnings cover everything.* The broader sources bring false positives, so they
  start behind a flag.
- *Use `-W`.* It makes the existing warnings fatal, but they still miss the cases above.
- *A separate taint pass*, as in the prototype, duplicates the epoch tracker and its handling of
  branches and loops.
- *A layout model inside the MCP server*, as in the prototype, already differed from generated C: it
  assumed a 4-byte `int` and alignments capped at the pointer size.
- *Parsing C headers* to resolve `C.` types is forbidden by V's interop rules.
- *A certificate tool* is not proposed: obligations read from source text are not evidence of what
  the compiler checked, and `v attest` already signs content hashes.

# Prior art

- **H (`hlangdev/h-lang`)**: `with_arena` blocks scope memory to a lexical region, and its built-in
  MCP server inspects symbols and ABIs.
- **Rust**: lifetimes reject arena escapes statically, also across calls, but need
  annotations, which are too invasive for V.
- **V**: the escape warnings of [vlang/v#32653](https://github.com/vlang/v/pull/32653), the
  `vlib/arena` module, and the `v mcp` server.

# Unresolved questions

- Should `-gc none` or `-freestanding` enable `-strict-arena` later, or should it stay separate?
- Should `v_abi_layout` be able to ask the target's C compiler for the size of a `C.` struct, when
  one is installed?

# Future possibilities

- Per-function summaries, so that the tracker follows arena memory through calls.
- The same layout model could check the C headers generated by the open `v c-api` work
  ([vlang/v#32658](https://github.com/vlang/v/pull/32658)).
