- Topic Name: `partial_evaluation`
- Start Date: 2026-12-16
- RFC PR: [vlang/rfcs#43](https://github.com/vlang/rfcs/pull/43)
- V Issue: [vlang/v#34505](https://github.com/vlang/v/issues/34505)
- Author: @metif12
- Implemented so far:
  [vlang/v#34518](https://github.com/vlang/v/pull/34518) (folding pass),
  [vlang/v#35075](https://github.com/vlang/v/pull/35075) (`-partial-eval`),
  [vlang/v#36406](https://github.com/vlang/v/pull/36406) (`v agent_ir`, which superseded
  [vlang/v#34519](https://github.com/vlang/v/pull/34519)), with fixes in
  [vlang/v#37999](https://github.com/vlang/v/pull/37999) and
  [vlang/v#38002](https://github.com/vlang/v/pull/38002)

# Summary

`v agent_ir` can already remove the functions and imports a program does not reach, and compare
two programs or two functions. It cannot use the fact that a parameter always has the same value.
This RFC proposes that missing step and the smaller changes that make it useful:

1. `v agent_ir chop --const-arg=name=expr` binds a parameter of the target function to a
   compile-time value, removes the branches that value rules out, and then removes the functions
   and imports that only those branches used.
2. `v agent_ir ir --const-arg=...` describes the same analysis in a second version of the shipped
   JSON document, `v.agent-ir/v2`.
3. `v agent_ir prove` uses `v verify --against`, so it covers functions with branches.
4. `v agent_ir verify` can compare the files a program writes, and can shrink a counterexample.
5. `-partial-eval` recomputes reachability after folding, so a function called only from a removed
   branch leaves the generated C.

There is no new command, no new syntax and no second compile-time evaluator. Values are computed by
the evaluator behind `$comptime(...)`. Nothing changes for a build that uses none of these options.

In this document **shipped** means present in V 0.5.3 at commit `edcebc49`, and **proposed** means
specified here and not implemented. Command output was produced with that commit, unless the text
says it is proposed.

# Motivation

V skips unused functions by default, but it decides what is used from the *shape* of the program.
A branch on a configuration field keeps everything it calls, even if the program only ever passes
one configuration. Take this complete program:

```v
module main

import json2
import os

struct Config {
	json  bool
	limit int
}

const prod = Config{
	json:  false
	limit: 8
}

struct Line {
	name string
	size int
}

fn as_json(line Line) string {
	return json2.encode(line)
}

fn render(cfg Config, name string) string {
	if name.len > cfg.limit {
		return 'too long'
	}
	line := Line{
		name: name
		size: name.len
	}
	if cfg.json {
		return as_json(line)
	}
	return '${line.name} ${line.size}'
}

fn main() {
	name := os.args[1] or { 'world' }
	println(render(prod, name))
}
```

`v run report.v abc` prints `abc 3`. `render` is only called with `prod`, whose `json` is `false`,
yet the JSON encoder is compiled in. Deleting the dead branch by hand, and then `as_json` and
`import json2`, gives (x86-64 Linux, built with `-b c`):

| | generated C | executable |
| --- | --- | --- |
| original | 23,258 lines | 1,231,408 bytes |
| residual | 11,418 lines | 542,402 bytes |

The shipped tool does most of this work already, but not the first edit:

```sh
v agent_ir chop --target-fn=render --out=residual.v --verify report.v
```

```text
chop: 0 function(s) and 0 import(s) removed
chop: 20 passed, 0 failed
```

If a person or an agent first deletes the three lines of `if cfg.json { ... }` and then runs the
same command, the tool removes the rest:

```text
chop: 1 function(s) and 1 import(s) removed
```

That deletion is mechanical: the value is known, and the compiler can evaluate the condition.
Leaving it to manual editing, or to a language model, adds a chance of error to the one step that
needs no judgement. The result is a smaller program to review and ship for one configuration, and a
smaller input for an agent.

Partial evaluation is the established name for this. For a program `P` with static input `s` and
dynamic input `d`, the *residual program* `P_s` satisfies `P_s(d) = P(s, d)` for every `d`.

# Guide-level explanation

## What exists today

`v agent_ir` has five subcommands. All are shipped:

| Subcommand | Purpose |
| --- | --- |
| `ir` (default) | print the call graph, constants, imports and target parameters as JSON |
| `chop` | write the program without unreachable functions and unused bare imports |
| `rewrite` | send the IR and source to an MCP tool and receive a V file |
| `verify` | compile two programs, run both on a corpus, compare exit code and output |
| `prove` | prove two versions of a scalar function equal with `v verify` |

The compiler flag `-partial-eval` is separate. It folds scalar literal constants and parameterless
functions that return one, then removes `if` statements whose condition became known. It works on
the program being compiled and writes no V source.

## Binding a parameter (proposed)

`--const-arg` states that a parameter of the target has a known value:

```sh
v agent_ir chop --target-fn=render --const-arg=cfg=prod --out=residual.v --verify report.v
```

```text
chop: main.render: cfg = Config{json: false, limit: 8}
chop: 1 branch(es), 1 function(s) and 1 import(s) removed
chop: 20 passed, 0 failed
```

`residual.v` is the original file without `import json2`, without `as_json`, and without the
`if cfg.json { ... }` statement in `render`.

Three properties are worth remembering:

- **The signature is unchanged.** Callers still pass `cfg`, so the file stays a drop-in
  replacement.
- **Only removal happens.** `cfg.limit` is not replaced by `8`, because that would free nothing and
  make the diff longer. The result is the original text minus some lines.
- **The binding is checked.** Every call that remains in the file must pass the same value.
  If `main` also called `render(debug, name)`, the command would fail.

## Errors (proposed)

Every message goes to standard error, and nothing is written. All of these exit with code 2, which
the tool already uses for invalid requests.

```text
chop: --const-arg: `main.render` has no parameter `config`; available: cfg, name
```

```text
chop: --const-arg: `cfg` is not a compile-time value: runtime binding `name` is not available
at compile time
```

```text
chop: --const-arg: report.v:47 calls `main.render` with a different `cfg`:
  bound:  Config{json: false, limit: 8}
  passed: Config{json: true, limit: 8}
```

```text
chop: --const-arg: `main.render` is used as a value at report.v:51, so its arguments are unknown
```

A binding that decides no branch is not an error. The tool says so and continues as it does today:

```text
chop: main.render: `cfg` decided no branch
```

## Rewriting by hand or with an agent

Folding removes what the values rule out. Going further, for example replacing a general encoder
with one fixed format, is a rewrite, and no folding rule justifies it. Such a candidate has to be
checked against the original. This is shipped:

```sh
v agent_ir verify --original=report.v --candidate=residual.v --certificate=check.json
```

```text
verify: 20 passed, 0 failed
```

A candidate that prints only the name is rejected with exit code 4 (the report is shortened):

```text
verify: 0 passed, 20 failed
  FAIL args=[]
    original (0): world 5
    candidate (0): world
```

Passing means that the corpus found no difference. It is a test, not a proof.

## Proving a scalar function

For functions in the subset `v verify` models, equality can be proved for every input. Take a fee
function specialized for `vip = false`. The binding is written as a precondition in both files:

```v
module main

fn fee(amount i64, vip bool, rush bool) i64
	requires
		!vip
{
	if amount < 0 || amount > 1000000 {
		return 0
	}
	if vip {
		return 0
	}
	if rush {
		return amount / 50 + 5
	}
	return amount / 50
}

fn main() {
	println(fee(1000, false, true))
}
```

With `fee.v` holding the same function without the `if vip` statement, this shipped command needs
Z3 or cvc5 and proves the two equal (the output is shortened):

```sh
v verify --only fee --against fee_old.v --preserve-contracts fee.v
```

```text
fee.v:3:4: proved same return value as fee_old.v in `fee`
15 proved, 0 disproved, 0 unknown; 2 functions checked; 0 skipped; 0 cached
```

If the candidate adds 6 instead of 5, the command exits with 1 and prints an input that shows the
difference:

```text
fee.v:3:4: same return value as fee_old.v can fail in `fee`
  counterexample:
  amount = 0 (i64)
  vip = false (bool)
  rush = true (bool)
```

The shipped `v agent_ir prove` rejects this function, because it accepts only a single return
expression. Under this proposal it writes the preconditions and runs the command above:

```sh
v agent_ir prove --original=old.v --candidate=new.v --target-fn=fee --const-arg=vip=false
```

# Reference-level explanation

## Shipped behaviour this builds on

The proposal depends on these properties of the current code:

- **`v agent_ir`** parses one file, runs `v -check` on it, and builds a call graph by name. An
  unresolved method call keeps every local method with that name, and a function used as a value is
  kept. Constant initializers and struct field defaults are always roots. Implicit calls and
  top-level script statements are missing from the graph, see [the roots](#roots-of-chop).
- **`chop`** removes whole functions with their comments and attributes, then single-line bare
  imports the remaining text does not mention. It keeps aliased, grouped and selective imports, and
  all types and constants. It requires `--target-fn`, and keeps what `main` reaches unless
  `--keep-main=false` is given.
- **`verify`** compares exit code and merged standard output and error. Each program has 30 seconds
  per case, and runs in the caller's directory with the caller's permissions. Certificates use the
  schema `v.specialize.certificate/v2`. With `--cache-dir` they are stored under a hash of both
  sources, the corpus, the `--contracts` option and the compiler commit.
- **`prove`** accepts integer and `bool` parameters and results and a single return expression. It
  limits `int`, `i64`, `i32` and `i16` to -100..100 and `u16`, `u32` and `u64` to 0..1000, and does
  not print those limits.
- **`-partial-eval`** runs after checking and after unused functions are found, and before the
  transform stage. It edits the syntax tree in place. It collects constants only if their value is
  a scalar literal, so a field such as `prod.json` is not folded. Integer results outside 32 bits
  are not folded.
- **Exit codes** are 0 for success, 1 for a build, run or I/O error, 2 for an invalid request, 3
  for a missing proof and 4 for a counterexample or a residual file that does not type-check.

## `--const-arg`

`--const-arg=<parameter>=<expression>` is accepted by `ir`, `chop`, `rewrite` and `prove`, and can
be repeated, like the shipped `--mcp-arg`. The text is split at the first `=`. It requires
`--target-fn`.

**Parameter.** It must be a parameter of the target. Receivers, `mut` and `shared` parameters,
references and generic targets are rejected. Naming the same parameter twice is an error.

**Value.** The expression is evaluated as if `$comptime(<expression>)` were written at module scope
in the target's file. Names of constants, literals, struct literals, enum values and calls to pure
functions therefore work, and runtime names and I/O do not. The set of supported types is whatever
`$comptime` can embed in a program. The value must be assignable to the parameter, by the
checker's normal rules for an argument.

**Call sites.** Every call to the target in the residual file must pass an argument that evaluates
to the bound value. This covers functions, constant initializers, struct field defaults, top-level
script statements and every `$if` branch, active or not. An argument that cannot be evaluated is an
error, and so is any use of the target as a value in those places. If the target is a method, an
unresolved call to a method with its name counts as a call. Inside the target the binding is in
effect, so a recursive call may pass `cfg` along. Values are compared by type and content, and
floats by bits.

Callers outside the file cannot be checked. The tool prints `chop: assumes cfg = ...` if the
residual file has neither a `main` function nor script statements, or no call to the target from
outside the target.

## Deciding conditions

The evaluator is `v.eval`, which already runs `$comptime` requests. It rejects runtime names, I/O,
C calls and globals, and has a step limit (`-meta-limit`, 1,000,000 by default) and a depth limit.
It needs two additions: starting an evaluation with named values in scope, so that `cfg.json` can
be evaluated with `cfg` bound, and reporting whether the result depends on the build, as defined
below. The tool must use the same preparation as the driver, not a copy.

Each condition in the body of the target gets one of three values:

| Condition | Result |
| --- | --- |
| `!a`, `(a)` | from `a`; unknown stays unknown |
| `a && b` | `false` if `a` is false; the value of `b` if `a` is true; otherwise unknown |
| `a \|\| b` | `true` if `a` is true; the value of `b` if `a` is false; otherwise unknown |
| names a parameter that is not bound, or a local | unknown |
| contains a type test (`is`, `!is`, `in [A, B]`) or a comparison with `none`, at any depth | unknown |
| depends on the build, as defined below | unknown |
| anything else | the evaluator's result, or unknown if evaluation fails |

The rule for `a && b` with unknown `a` and false `b` is deliberate: `a` may have an effect, so the
condition cannot be dropped. A failed evaluation, including a panic or the step limit, leaves the
branch in place and never fails the command. Type tests and `none` comparisons stay because they
narrow a type: after `if s is T` is replaced by its block, `s.x` may not compile, or a generic call
with `s` may select another instance.

**Build-dependent values.** The residual file may be built later with other flags or for another
target, so a result that depends on them is unknown. For `--const-arg` and call-site arguments it is
an error. A result depends on the build if its evaluation, including called functions and constant
initializers, reaches one of these:

- a compile-time construct other than `$comptime(...)` or `$name(...)`, such as `$if`, `$d` or
  `$env`, or a function with an `@[if flag ?]` attribute;
- a pseudo variable such as `@OS` or `@LINE`, or a `sizeof` or `__offsetof` expression;
- a declaration in a file chosen by platform or flag, such as `x_linux.v` or `x_d_flag.v`;
- an arithmetic overflow, a shift count out of range or a cast that loses information, because
  `-check-overflow` and `-check-casts` turn these into panics.

`int` has 64 bits on 64-bit targets and 32 bits on 32-bit targets. Conditions and values are
therefore evaluated at both widths, and a difference also counts as build-dependent. The check has
to follow the source of `$comptime` constants, not the values the driver put in their place.

## Removing branches

Only statements of the target function are edited, never expressions:

1. For an `if` statement, a link whose condition is false is removed. A link whose condition is
   true becomes the final `else`, and later links are removed. Links with unknown conditions stay.
   If a single block is left without a condition, it replaces the statement.
2. For a `match` statement, if the subject and every pattern up to the first match can be
   evaluated, the selected branch replaces the statement. A `match` on a type is left alone.
3. A kept block loses its braces, unless it declares a name or contains a `defer` at its own level.
   Those need the scope, so the braces stay.
4. If the kept block ends in a statement after which V reports unreachable code, such as `return`,
   the statements after it are removed, because that report is an error.
5. An `if` or `match` whose value is used, an `if` guard (`if x := f() {`) and a `$if` are left
   alone.

The edits are made on source ranges, as `chop` does today, so comments and layout elsewhere are
untouched. Comments inside a removed range go with it. If the input was formatted, the output is
formatted with `v fmt`.

The tool then parses the edited text and runs the reachability and import steps on it, with the
roots described next. A local variable that became unused is kept, since its initializer may have an
effect, and the compiler prints its usual warning.

Applied to the example: `name.len > cfg.limit` names `name`, so it is unknown and stays. `cfg.json`
evaluates to `false`, so rule 1 removes the statement. `as_json` loses its only caller, and then
nothing mentions `json2.`, so its import goes too.

## Roots of `chop`

The shipped `chop` also removes functions that run without a call it can see. For example, it
removes `fn init()` and `fn cleanup()`, and a custom `str` method or `==` operator. The residual
file still compiles but behaves differently, and only `--verify` can notice. This has to be fixed
before `--const-arg` is added. The roots must also include:

- `init` and `cleanup`, and in `_test.v` files the `test_` functions, `testsuite_begin`,
  `testsuite_end`, `before_each` and `after_each`;
- functions marked `@[export]` or `@[markused]`;
- everything named in top-level script statements, or in any `$if` branch, active or not;
- every method and operator overload, because string interpolation, operators, loops and interfaces
  in other modules call them without naming them. Later versions can keep fewer, if they use the
  compiler's own analysis of used functions.

`--keep-main=false` leaves out `main` only. Script statements stay in the file, so what they name is
always kept.

## Agent IR version 2

`v.agent-ir/v2` keeps every field of the shipped `v.agent-ir/v1` with the same name and meaning:
`schema`, `tool`, `compiler`, `source`, `target`, `constants`, `imports`, `nodes`, `edges`,
`reachable`, `external` and `check`. It adds three fields, always present:

| Field | Content |
| --- | --- |
| `const_args` | `name`, `typ` and the evaluated `value` of each binding, in parameter order |
| `branches` | `line`, `condition` and `value` (`true`, `false` or `unknown`) of each condition in the target, in source order |
| `residual` | `reachable` and `imports` after the branches are removed, sorted |

`reachable` still describes the original program. Without `--const-arg`, `const_args` is empty and
`residual` equals the original sets. For the example the new fields are:

```json
{
  "const_args": [
    {
      "name": "cfg",
      "typ": "Config",
      "value": "Config{json: false, limit: 8}"
    }
  ],
  "branches": [
    { "line": 26, "condition": "name.len > cfg.limit", "value": "unknown" },
    { "line": 33, "condition": "cfg.json", "value": "false" }
  ],
  "residual": {
    "reachable": ["main.render"],
    "imports": []
  }
}
```

The sets follow the root of `ir`, which is the target alone, so `os` is absent here although `main`
uses it. `v agent_ir ir` prints version 2 once this lands. `verify --from-ir` reads both versions.
The determinism rules of version 1 apply: fixed key order, sorted collections, and no timestamps or
added absolute paths. `rewrite` sends the version 2 document and the unmodified source, and the
MCP contract is otherwise unchanged.

## `prove`

`v verify` can now compare a function with an older version of its file (`--only` with
`--against`), or with a reference function in the same module (`--equivalent`), including branches
and local variables. `prove` should use that instead of its own wrapper:

1. Copy both files to a temporary directory. For each `--const-arg` add
   `requires <parameter> == <value>` to the target in both copies.
2. Run `v verify --agent --only <target> --against <original> --preserve-contracts <candidate>`.
3. Report `proved` only if `v verify` succeeds. Report `disproved`, with the counterexample, only
   if the comparison of the return values is the goal that fails. Report `unknown` for everything
   else, and name the goal, for example a multiplication that may overflow.

Exit codes stay 0, 4 and 3. The built-in input limits go away. A function that is only safe for
some inputs states that range in its own `requires` clause, where a reader can see it. This makes
some calls that print `proved` today print `unknown`. That is intended, because those proofs cover
only the unstated range.

What can be proved is what `v verify --against` accepts: integer, `bool`, string and dynamic array
inputs, scalar results, and no calls. A struct parameter such as `cfg` above is outside that
subset. `prove` exits with 2 and the message of `v verify`, and `verify` remains the check for such
targets.

## `verify`

**`--work-dir=<dir>`** compares written files. For every run the tool copies `dir` to a fresh
directory and starts the program there. Both programs use the same path, one after the other, so
output that contains the path still matches. After each run it records the relative path and
SHA-256 of every regular file. A difference fails the case:

```text
  FAIL args=['a']
    files: only the original wrote `out/a.txt`
```

Files outside that directory, network traffic and timing are not observed, and the help text must
say so. The SHA-256 of the starting tree becomes part of the cache fingerprint and a new
certificate field `work_dir_sha256`, so the certificate schema becomes
`v.specialize.certificate/v3`. Files with another schema are already ignored by the cache.

**`--shrink`** reduces the first failing case. It tries, in this order, to empty standard input, to
drop an argument, to replace a number by `0`, and to halve a string, and keeps a change if the case
still fails. It stops when no change helps or after 200 runs of the two programs, and prints
`shrunk: args=[...]`. It uses no randomness. The exit code remains 4.

## Reachability after `-partial-eval`

Today the compiler finds the used functions first and folds afterwards:

```text
parse -> check -> find used functions -> [-partial-eval] -> transform -> generate
```

The call in a removed branch disappears, but the function it called was already selected. In this
program `-partial-eval` removes the call, and the generated C still contains `dead` and its string:

```v
const verbose = false

fn dead() {
	println('dead_marker')
}

fn main() {
	if verbose {
		dead()
	}
	println('alive')
}
```

Proposed: if the pass removed at least one branch, the compiler computes the used functions again
before the transform stage.

```text
parse -> check -> find used functions -> [-partial-eval -> find used functions] -> transform -> ...
```

The result must be a subset of the first one. Type checking is not affected: code in a removed
branch is still checked, as it is now. Folding itself does not grow. In particular the pass does
not learn to read struct constants, because `$comptime` already does that. `if $comptime(prod.json)
{ ... }` has a literal condition after evaluation, and `-partial-eval` then removes the statement.

## Interactions

- **`$if`** statements are never edited, and all their branches count for reachability and call
  sites. The shipped graph has only the active branches, so the tool has to read the others too.
- **Generics.** A call inside a retained generic function is checked like any other. An argument
  whose value depends on a type parameter cannot be evaluated, so it is an error.
- **Modules.** `v agent_ir` works on one file, and this RFC does not change that. A file that needs
  declarations from its siblings is outside its scope.
- **Trust.** `ir`, `chop` and `prove` do not run the program. `verify`, and `--verify` on `chop`
  and `rewrite`, run both programs without isolation, as documented today.

## Implementation plan

Each step is useful alone and can be one pull request:

| Step | Change | Accepted when |
| --- | --- | --- |
| 1 | reachability after `-partial-eval` | `dead` and `dead_marker` above are absent from the C file; `-partial-eval` tests still pass |
| 2 | `ir --const-arg`, schema v2 | the JSON above is produced for `report.v`, and twice the same; `verify --from-ir` reads v1 and v2 |
| 3 | complete roots for `chop`, then `--const-arg` | `report.v` loses one branch, `as_json` and `json2`, and passes `--verify` |
| 4 | `prove` through `v verify` | `fee` is proved for `vip=false`; the `+ 6` variant is disproved |
| 5 | `verify --work-dir`, `--shrink` | a candidate that skips a file write fails; a known failing case shrinks to one argument |

Step 3 also needs a test for each of these:

- each error message above, with nothing written;
- an `else if` chain with a false first link and one with a true middle link;
- an unknown left operand of `&&` with a false right operand, which must stay;
- a kept block with a local that has the same name as a later local;
- a kept block with a `defer`, and one that ends in `return`;
- a `match` on a bound enum field;
- `if s is T` with `s` bound, followed by `s.x` or a generic call with `s`, and `if s !is T` that
  returns early: both must stay;
- a condition that calls a function containing `$if extra ?`, one that uses `@OS`, and one whose
  result differs between 32-bit and 64-bit `int`: all must stay;
- a call with another value in a constant, a struct field default, a script statement and an
  inactive `$if` branch: each is an error;
- each root listed above: it stays, and the program prints the same as before;
- a recursive target, and a call that passes an equal value written differently (`0x10` and `16`).

All steps update `cmd/tools/vagent_ir/README.md`, and step 2 adds the missing `v help agent_ir`.

**Performance target.** A build without `-partial-eval` must execute no new code, so there should
be no change in retired instructions, measured as described in `vself_speed.md`. The cost of the
second reachability run with the flag has not been measured, and step 1 should report it.

# Drawbacks

- **The result is a fork.** A chopped file has to be generated again when the original changes. It
  should be a build output, not a second source file that is edited by hand.
- **Small functions gain little.** The benefit comes from what the removed branch kept alive. If
  `json2` is used elsewhere in the program, nothing large disappears.
- **The call graph is by name.** It keeps every method, and too much if names are
  shared, so the result may be larger than expected.
- **Tests are not proofs.** `verify` checks a finite corpus of arguments and standard input. A
  rewrite can be wrong on an input nobody tried. A certificate records hashes and counts and is not
  signed.
- **Maintenance.** The JSON schema and the certificate are formats that other programs read, so
  changing them has a cost. The tool is young, and both have changed already.

# Rationale and alternatives

## Why not `$comptime`?

V already evaluates code during compilation. `$fibonacci(12)` and `$comptime(prod.limit > 4)` are
replaced by their value, and the evaluator handles loops, structs, maps and errors. If a condition
depends only on constants, writing `if $comptime(prod.json)` is the right tool, and this RFC adds
nothing to it. Three things remain:

- **Parameters.** `$comptime` cannot read one, by design, as the example below shows. The function
  is right to take a parameter, since other callers may pass something else. Specializing it for
  one program is a decision about that program, not about the function.
- **Dependencies.** Evaluating a condition gives `if false { ... }`. The called functions stay in
  the generated C, as shown above, and the import stays in the source. `$if $comptime(...)` is not
  a supported form.
- **Source.** `$comptime` changes the program being built. `chop` writes V source that can be read,
  compared, tested and compiled by an unmodified compiler.

This program does not compile. The error says that the runtime binding `cfg` is not available at
compile time:

```v failcompile
struct Config {
	json bool
}

fn render(cfg Config) string {
	if $comptime(cfg.json) {
		return 'json'
	}
	return 'text'
}

fn main() {
	println(render(Config{}))
}
```

What is shared is the evaluation. A second set of rules for folding integers, strings or floats
would sooner or later disagree with the first, so this RFC does not define one.

## Why extend `v agent_ir`, not add a command?

An earlier draft proposed `v specialize` with its own options, IR and certificate. `v agent_ir` has
been merged since, with the same pieces. Two commands with two JSON formats for one job would be
worse than either.

## Why check call sites?

Without the check, `--const-arg` would be a promise by the user, and a wrong promise would silently
produce a wrong program. The check is cheap, because the tool already has the call graph and the
evaluator.

## Why not leave it to the linker or the C compiler?

Link-time optimization can remove functions after constants are propagated in C. It does not reduce
the V source, its imports or the generated C, and it produces nothing that can be reviewed. Without
this RFC, the dead branch has to be deleted by hand before `chop` is useful.

# Prior art

- Y. Futamura, *Partial Evaluation of Computation Process: An Approach to a Compiler-Compiler*
  (1971), which describes compilation as the specialization of an interpreter.
- N. D. Jones, C. K. Gomard and P. Sestoft, *Partial Evaluation and Automatic Program Generation*
  (1993), the standard text. Its main warning, that unrestricted unfolding may not terminate and
  can grow the code, is why this RFC only removes code.
- Zig `comptime`, D compile-time function execution and C++ `constexpr` evaluate code that the
  author marked. This is the space `$comptime` covers in V.
- JavaScript bundlers replace constants such as `process.env.NODE_ENV`, then remove dead branches
  and unused imports. It is the closest tool in practice. They do not check that a binding holds at
  every call.
- Erik Meijer's talk "The AI Chop Shop" proposes language models that cut general programs down to
  what one use needs. Here the mechanical part is done by the compiler, and a model is optional.
- In V: `$comptime` ([documentation](https://github.com/vlang/v/blob/master/doc/meta.md)),
  `v verify` ([documentation](https://github.com/vlang/v/blob/master/doc/formal_verification.md)),
  and [vlang/rfcs#21](https://github.com/vlang/rfcs/pull/21).

# Unresolved questions

To settle before this RFC is accepted:

- Is it acceptable that `prove` reports `unknown` for functions it "proves" today within unstated
  input limits? This RFC says yes.

To settle during implementation:

- Should `ir` print version 2 always, or only with `--const-arg` for one release? This RFC proposes
  always, since all version 1 fields remain.
- Can the second reachability run reuse data from the first, or is a full run cheap enough?

Out of scope: specializing several functions or modules in one run, and removing unused types and
constants.

# Future possibilities

- **Following a value into callees.** If every retained call of a function passes the same value
  for a parameter, the call-site rule holds for that function too, and the binding could spread
  from the target to the functions it calls.
- **Dropping the parameter.** Once a parameter is bound and no longer read, it could be removed
  from the function and its calls, which would also release types such as `Config`.
- **Whole modules.** The same analysis over all files of a module would allow chopping a library.
- **`v mcp`.** The language tools server could offer `ir` and `chop`, so editors need no extra
  setup.
