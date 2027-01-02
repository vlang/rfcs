- Topic Name: `errdefer`
- Start Date: 2026-12-23
- RFC PR: [vlang/rfcs#51](https://github.com/vlang/rfcs/pull/51)
- V Issue: [vlang/v#35851](https://github.com/vlang/v/issues/35851)

# Summary

Add `errdefer { ... }`. It works like `defer { ... }`, but the block runs only
when the function returns an error.

# Motivation

Some cleanup is needed only on failure: remove a half-written file, roll back a
transaction, close a connection that the caller will never receive. `defer`
cannot do this alone, because it also runs on success. So the cleanup is
repeated at every place that can fail:

```v
import os

fn write_new(path string, data []u8) ! {
	mut f := os.create(path)!
	f.write(data) or {
		f.close()
		os.rm(path) or {}
		return err
	}
	f.close()
}
```

Or it is guarded by a flag. vlib does this by hand in several places:

- `listen_tcp_addr` in `vlib/net/tcp.c.v`
- `listen_stream` in `vlib/net/unix/stream.c.v`
- `configure_socket` in `vlib/net/websocket/io.v`
- `read_payload` in `vlib/net/websocket/message.v`
- `compress`, `decompress` and `decompress_bounded` in
  `vlib/compress/brotli/brotli.c.v`

All of them have this shape:

```v ignore
mut keep_socket := false
defer {
	if !keep_socket {
		s.close() or {}
	}
}
// ... steps that can fail ...
keep_socket = true
return listener
```

# Guide-level explanation

The examples with `errdefer` are proposed syntax.

```v ignore
import os

fn write_new(path string, data []u8) ! {
	mut f := os.create(path)!
	errdefer { os.rm(path) or {} }
	defer { f.close() }
	f.write(data)!
}
```

On success the file is closed and stays. If the function returns an error, the
file is closed, then removed. `defer` and `errdefer` blocks share one stack, and
run in reverse order, so cleanup steps can depend on each other.

`errdefer` is also useful when a function hands a resource to its caller. The
caller closes it on success; the function closes it on failure:

```v ignore
import net

fn open_session(addr string) !&net.TcpConn {
	mut conn := net.dial_tcp(addr)!
	errdefer { conn.close() or {} }
	conn.write_string('HELLO\n')!
	return conn
}
```

Use `defer` for cleanup that is always needed, such as unlocking a mutex. Use
`errdefer` for cleanup that is needed only when the function fails.

# Reference-level explanation

## Syntax

`errdefer` is a contextual keyword. It is one only when it starts a statement
and is directly followed by `{`. Everywhere else it is an ordinary identifier:
`errdefer(x)` is a call, and functions and variables named `errdefer` keep
working. There is no `errdefer(fn)` mode.

`errdefer` is allowed only in a function or closure that returns a Result
(`!` or `!T`). Anywhere else, including `main` and functions returning `?T`, it
could never run, so it is a compile error:

```
error: `errdefer` can only be used in a function that returns a Result
```

## When it runs

An `errdefer` block runs when control leaves its scope because the enclosing
function returns an error. These return an error:

- `return e`, where `e` is an error value: `err`, `error('...')`, or a custom
  error struct;
- `return call()`, where `call()` returns a Result which turns out to be an
  error (this is decided at run time);
- `call()!`, when `call()` fails;
- any of these inside an `or {}` block, for example `or { return err }`.

As with `defer`, the return expression is evaluated first, then the blocks run.

These do not return an error, so they do not trigger `errdefer`:

- returning a normal value, also from an `or {}` block;
- an error handled by `or {}` with a default value, `break` or `continue`.

Options play no part: `?` propagation and `return none` belong to functions
returning `?T`, where `errdefer` is not allowed.

Test functions declared as `fn test_x() !` follow the same rules.

## Scope and order

`errdefer` belongs to the block it is written in, like `defer`. Returning an
error leaves all open scopes of the function. The pending `defer` and `errdefer`
blocks of each scope run in reverse order, innermost scope first:

```v ignore
fn order() ! {
	defer { println('defer 1') }
	errdefer { println('errdefer 1') }
	if true {
		defer { println('defer 2') }
		errdefer { println('errdefer 2') }
		return error('boom')
	}
}
// prints: errdefer 2, defer 2, errdefer 1, defer 1
```

When a scope ends without returning an error, its `errdefer` blocks are
discarded. So an `errdefer` inside an `if` block does not cover errors returned
after that block:

```v ignore
if create_dir {
	os.mkdir(dir)!
	errdefer { os.rmdir(dir) or {} } // covers only the rest of this `if` block
}
step()! // if this fails, `dir` is not removed
```

All blocks follow this rule, including `match` branches and `or {}` blocks. Each
loop iteration has its own `errdefer` blocks. An error returned by a closure
triggers only the blocks inside that closure.

## The body

The body has the same restrictions as a `defer` body: no `return`, no `!` or `?`
propagation, no `break` or `continue` out of the block. `defer` and `errdefer`
blocks cannot be nested in each other. Errors inside the body are handled with
`or {}`.

The body cannot read or change the error being returned: no `err` is bound for it.

## Panics

`errdefer` does not run on a panic: not while the panic unwinds the stack, nor
when the function returns after `recover()`. In programs that call `recover()`,
a panic does run pending `defer` blocks, so use `defer` for cleanup that must
survive a panic.

## Ownership and autofree

The body runs only on error paths, and the analysis must take that into account:

- On the success path, a value used in the body can still be returned or moved,
  as `conn` is in `open_session`.
- On the error path, a value freed by the body must not be freed again by
  autofree or by ownership cleanup.

## Backends and tools

Every backend, compile-time evaluation, the ownership analysis and `v verify`
must either implement exactly these rules or reject `errdefer` with a
diagnostic. None of them may treat it as a plain `defer`: that would release
resources which the caller has just received.

# Drawbacks

- It is one more statement to learn in a language that values a small surface.
- An `errdefer` in an inner block covers less than a reader may expect.
- The compiler has to tell error returns from successful ones at every exit,
  which `defer` does not need.

# Rationale and alternatives

**`defer` with a flag** works today:

```v
import os

fn write_new(path string, data []u8) ! {
	mut f := os.create(path)!
	mut ok := false
	defer {
		if !ok {
			os.rm(path) or {}
		}
	}
	defer { f.close() }
	f.write(data)!
	ok = true
}
```

It needs a mutable flag, which must be set before every successful return. If
one is missed, the function cleans up what it has just returned. A `defer` block
cannot check the result itself, because `$res()` is rejected in functions that
return a Result.

**Cleanup in each `or {}` block** covers one failing call at a time. It is easy
to forget when a new failing call is added.

**Other names.** `defer error { ... }` would add a second kind of `defer` mode
next to `defer(fn)`. `catchdefer` refers to `catch`, which V does not have.
`errdefer` is short, matches V's `err`, and is known from Zig.

**A success-only form** is not a goal: that code can be written before the
successful `return`.

# Prior art

- **Zig** has `errdefer`, block-scoped and in the same stack as `defer`.
- **D** has `scope(failure)` next to `scope(exit)`. It is triggered by
  exceptions.
- **Go** has only `defer`. The common form is a named `err` result, which the
  deferred function checks.
- **Swift** has only an unconditional `defer`.
- **Rust** uses destructors: a guard value cleans up when dropped, unless it is
  disarmed on success.

# Unresolved questions

- How precise must the ownership analysis be for values that are used in an
  `errdefer` body and moved on only some of the success paths? The two rules
  above hold in any case.

# Future possibilities

None are planned.
