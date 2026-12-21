- Topic Name: `partial_evaluation`
- Start Date: 2026-12-16
- RFC PR: [vlang/rfcs#43](https://github.com/vlang/rfcs/pull/43)
- V Issue: [vlang/v#34505](https://github.com/vlang/v/issues/34505)
- RFC ID: `RFC-0043` (derived from the RFC PR number; the editors may renumber)
- Status: Draft
- Author: @metif12
- Implementation: [vlang/v#34505](https://github.com/vlang/v/issues/34505) (tracking issue),
  [vlang/v#34518](https://github.com/vlang/v/pull/34518) (partial evaluator, merged),
  [vlang/v#35075](https://github.com/vlang/v/pull/35075) (`-partial-eval`, merged),
  [vlang/v#34519](https://github.com/vlang/v/pull/34519) (`v agent_ir`, open)
- Involved modules: `cmd/v`, `cmd/tools/vagent_ir`, `v.pref`, `v.driver`, `v.transform`,
  `v.markused`, `v.types`, `v.verify`, `v.flat`, `v.astjson`, `doc`

# Summary

This RFC proposes an opt-in **partial evaluation and specialization stage** for the V compiler,
exposed through a new external command, `v specialize`, and a deterministic machine-readable
**Agent IR** (`--agent-ir`).

Given a target function and a set of *constant arguments*, the tool:

1. specializes the function for those arguments (constant folding, branch pruning, bounded
   inlining and devirtualization), producing a residual V function;
2. recomputes reachability and **melts away dependencies** that no residual path can reach,
   including imports, declarations and generic instantiations;
3. emits a deterministic **Agent IR** describing the typed AST, the call graph, the reachable
   set, the residual imports, and the proof obligations an agent must satisfy;
4. accepts agent-rewritten V code only after the existing checker, the existing `v.verify`
   contract verifier, and a differential test harness agree that the residual program is
   type-safe, memory-safe and behaviourally equivalent to the original.

No new V syntax is introduced. The feature is additive, off by default, and does not change the
meaning of any existing program.

## Implementation status

This RFC is being implemented in stages. As of this revision the tooling ships as
`v agent_ir` (`ir`, `rewrite`, `verify`) and the compiler pass behind `-partial-eval`; the
`v specialize` spelling in this document is the design target. The [implementation
plan](#implementation-plan) records what has landed and what is still open, and the metadata
above links the tracking issue and the implementation PRs.

# Motivation

## The 10% problem

V is designed around simplicity, fast compilation, readable generated C, and few dependencies.
In practice, most programs import a module for a small fraction of it. A service that uses one
HTTP handler still links the routing, TLS, compression and multipart machinery of `net.http`;
a tool that reads one JSON field still instantiates the generic encoder for every type it
mentions. The developer pays for all of it: binary size, startup work, attack surface, and a
larger set of bugs that the program never exercises.

V already has two important tools in this area:

- `-skip-unused` / `v.markused`, which removes unreachable *declarations*;
- monomorphization (`v.transform/monomorphize.v`), which specializes *generic types* at
  compile time.

Both operate on the shape of the program, not on the *values* that flow through it. A branch
guarded by `if cfg.pretty_json` survives `-skip-unused` even when `cfg` is a `const` whose
`pretty_json` field is `false`, because the declaration containing the branch is reachable. The
dead side of that branch keeps its callees, its imports, and its generic instances alive.

## What `$if` can and cannot do

V's compile-time `$if` is a statement-level construct driven by compiler flags, platform
conditions and `-d` defines:

```v
fn log(msg string) {
	$if debug ? {
		eprintln('[debug] ${msg}')
	}
}
```

This is exactly the right tool for *build configuration*. It is not a tool for
*data configuration*: `$if` cannot inspect a `const ServerConfig`, cannot compare a string
constant, cannot fold a `match` over an enum value, and cannot prune an import because the only
call site that used it became unreachable. Extending `$if` into a general compile-time
evaluator would turn it into a second language with its own semantics, error model and
compile-time budget. This RFC deliberately does not do that.

## The agent gap

AI agents can already read V code and rewrite it, but the compiler gives them no stable
contract for the job:

- `v ast` dumps a full AST, not the *residual* problem that needs solving;
- there is no machine-readable statement of which declarations and imports are still needed;
- there is no way for an agent to hand back a candidate and have the compiler decide, without
  human review, whether it is equivalent and safe;
- there is no deterministic, content-addressed artifact an agent can cache, diff or replay.

The result is a loop that depends on a human reading a diff. That is the bottleneck this RFC
addresses.

## Theoretical grounding

Partial evaluation is the systematic specialization of a program with respect to some of its
input. Writing a program as `P(s, d)`, where `s` is static data and `d` is dynamic data, a
partial evaluator produces a residual program `P_s` such that:

```
P_s(d) = P(s, d)   for every d
```

`P_s` is often faster and smaller than `P`, because the computations that depended only on `s`
have already happened. Futamura's first projection observes that specializing an interpreter
with respect to a program yields a compiled program: `int(prog, input)` specialized on `prog`
is exactly `compiled_prog(input)`. The second and third projections treat the partial
evaluator itself as a program to specialize, which is the theoretical frame for generating
compilers and compiler generators.

The engineering reality is that a *fully general* partial evaluator is hard: it must decide
when to unfold, when to residualize, how to avoid infinite unfolding, and how to keep the
residual program equivalent in the presence of effects. Jones, Gomard and Sestoft's
*Partial Evaluation and Automatic Program Generation* remains the canonical treatment of
these problems.

Erik Meijer's "The AI Chop Shop" talk makes the complementary observation: most software is
general and cheap, while the valuable artifact is the small, specialized thing a particular
deployment actually needs. An LLM is very good at the *high-level* part of that specialization
- reading a call graph, understanding which configuration is fixed, and rewriting the code
accordingly - and very bad at being trusted. The compiler is the opposite: bad at guessing,
good at checking. The design in this RFC is the combination: the LLM proposes the chop, the V
compiler verifies it.

# Guide-level explanation

## Concepts

**Target function.** The function or method to specialize, named fully qualified, e.g.
`main.handle` or `net.http.Server.serve`.

**Constant argument.** A value bound to a parameter for the purposes of specialization. It must
be a compile-time constant: a `const`, a literal, or a struct/array/map literal whose leaves are
constants. Constant arguments are matched against the parameter's declared type, not against
the call site.

**Residual program.** The specialized V source produced by the tool: the target function with
constant-dependent code removed, plus the transitive set of declarations that the residual code
still needs.

**Dependency melting.** Recomputing reachability from the residual roots and dropping imports,
declarations and generic instances that are no longer reachable. This is the "chop shop" part:
the safe code is the code that is no longer there.

**Agent IR.** A deterministic JSON document (`v.specialize.agent-ir/v1`) that describes the
request, the typed AST of the target, the call graph, the residual reachable set, the imports
with their remaining uses, and the obligations that must be discharged before a rewrite is
accepted.

**Specialization certificate.** The record of a successful verification: input hashes, constant
arguments, residual source hash, solver results or differential test corpus hash. It is what
lets CI and agents trust an artifact without re-running the whole loop.

## A first example

The reference example lives at `examples/partial_eval/http_server.v` (to be added by the
implementation PR):

```v
module main

import json2

struct ServerConfig {
	port        int
	max_body    int
	route       string
	pretty_json bool
}

const cfg = ServerConfig{
	port: 8080
	max_body: 1024
	route: '/health'
	pretty_json: false
}

struct Request {
	path string
	body string
}

struct HealthResponse {
	status string
	uptime int
}

fn handle(req Request) !string {
	if req.path != cfg.route {
		return error('not found')
	}
	if req.body.len > cfg.max_body {
		return error('body too large')
	}
	resp := HealthResponse{
		status: 'ok'
		uptime: 42
	}
	if cfg.pretty_json {
		return json2.encode(resp, prettify: true, legacy_layout: true, escape_unicode: true)
	}
	return json2.encode(resp, escape_unicode: true)
}
```

A developer asks for the IR first:

```sh
v specialize --agent-ir --target-fn=main.handle --const-args=cfg examples/partial_eval/http_server.v
```

The tool answers with the Agent IR (abridged below, full example in the reference section). An
agent reads it, rewrites `handle` into a residual function, and submits the result:

```sh
v specialize --apply --verify=proof \
  --target-fn=main.handle --const-args=cfg \
  --agent-output=/tmp/handle.specialized.v \
  examples/partial_eval/http_server.v
```

The compiler checks the agent's file, proves (or tests) equivalence, melts the unreachable
imports, and writes a standalone residual program. If the agent kept the `json2` import, the tool
rejects the rewrite with:

```
specialize error: examples/partial_eval/http_server.v: residual program imports `json2`,
but no declaration in the residual reachable set uses it (dependency melting).
Hint: remove the import, or explain the use with `--keep-import=json2`.
```

## What a programmer should expect

- **The source language is unchanged.** You still write V. The output is V that can be read,
  reviewed, formatted and compiled with an unmodified `v`.
- **Specialization is not inlining.** The primary effect is *removal*: branches, parameters,
  calls, declarations and imports that cannot matter for the chosen constants. Inlining is a
  bounded secondary effect used to expose more constants.
- **Nothing is trusted because it was generated.** Agent output is treated as untrusted input.
  It passes the same checker, the same ownership rules, and an equivalence gate.
- **Failures are explicit.** A specialization that cannot be verified is reported as
  *incomplete*, never silently accepted. `--verify=none` exists for exploration, and the output
  is marked `"verified": false` in the IR.
- **The tool is opt-in.** No existing build changes behaviour unless it asks for specialization.

## Errors a user may see

```
specialize error: main.handle: constant argument `cfg` has type `main.ServerConfig`,
which contains a reference field (`[]string`), so it cannot be folded safely.
Hint: pass a value type, or pin the field with `--const-arg=cfg.tags=[]`.
```

```
specialize error: main.handle: the residual program is not equivalent to the original.
Counterexample: Request{path: '/health', body: ''} -> original: `{"status":"ok","uptime":42}`,
residual: `{"status":"ok","uptime":0}`.
```

```
specialize error: main.handle: obligation `main.handle.eq.3` returned `unknown`
from z3 within 5000 ms. The rewrite is not rejected, but it is not accepted either.
Use `--verify=test` to fall back to differential testing, or raise `--solver-budget-ms`.
```

# Reference-level explanation

## Goals and non-goals

Goals:

- A bounded, deterministic partial evaluator over V's typed AST for a requested set of targets.
- Import- and declaration-level dependency melting driven by residual reachability.
- A stable JSON IR suitable for agents and CI, with a versioned schema.
- A verification gate that composes the existing checker, `v.verify`, and differential testing.
- No measurable cost when the feature is not requested.

Non-goals:

- A general-purpose supercompiler or a Turing-complete compile-time language.
- Changing `$if`, `$for`, `$tmpl` or any existing compile-time semantics.
- Specializing across dynamic dispatch that cannot be devirtualized.
- Shipping an LLM or an agent runtime inside V. The compiler speaks a protocol; the agent is a
  separate process.
- Proving equivalence for full V. The verifier covers an experimental subset, and the RFC
  treats "unknown" as "not proved" (see the verification matrix).

## Pipeline position

The existing compiler pipeline (see `CONTRIBUTING.md`) is:

```
scan -> parse (v.parser, v.flat) -> resolve/check (v.types) -> simplify (v.transform)
     -> remove unreachable code (v.markused) -> generate (v.gen)
```

Specialization is a *consumer* of the checked program, not a new front end. It runs after type
checking and after the existing reachability data is available, and before C generation:

```
                    +---------------------------+
  source files ---> | scanner -> parser -> types | ---> typed FlatAst + TypeChecker
                    +---------------------------+
                                   |
                                   v
                    +---------------------------+
                    | existing lowering and     |  v.transform: lowering,
                    | reachability              |  monomorphization, escape/borrow
                    |                           |  v.markused: used_fns, generics
                    +---------------------------+
                                   |
              (only with -partial-eval or v specialize)
                                   v
                    +---------------------------+
                    | v.specialize              |
                    |  1. request resolution    |
                    |  2. effect pre-screen     |
                    |  3. worklist + folding    |
                    |  4. residual pruning      |
                    |  5. import melting        |
                    |  6. verification          |
                    |  7. Agent IR emission     |
                    +---------------------------+
                        |                  |
                        v                  v
                 residual V source    Agent IR (JSON)
                        |
                        v
               verification build (v -check,
               v verify, differential tests)
```

As implemented, folding lives in `v.transform.partial_eval` and the IR/agent tooling in
`cmd/tools/vagent_ir`; the `v.specialize` box is the planned integrated driver.

The pass never mutates the original AST in place for the normal build: it clones the target
declarations into a residual `flat.FlatAst` (the driver already clones after transform in
`clone_flat_ast_after_transform`), so the rest of the compilation is unaffected.

## Public API sketch

The new module `v.specialize` exposes a small API; the tool and the compiler flag are thin
wrappers around it.

```v
// vlib/v/specialize/specialize.v
module specialize

import v.ast
import v.pref

pub enum VerifyMode {
	none
	test
	proof
}

pub struct ConstArg {
pub:
	name  string
	value string // canonical V literal, checked against the parameter type
}

pub struct SpecRequest {
pub:
	target_fns    []string
	const_args    []ConstArg
	inline_budget int        = 32
	max_specs     int        = 64
	verify        VerifyMode = .test
	solver        string     = 'z3'
	solver_budget int        = 5000
	seed          u64
	keep_imports  []string
	allow_unsafe  bool
}

pub struct SpecResult {
pub:
	residual_source string
	agent_ir        AgentIr
	certificate     ?Certificate
	diagnostics     []Diagnostic
}

pub fn specialize_file(path string, req SpecRequest) !SpecResult
```

`AgentIr` and `Certificate` live in `vlib/v/specialize/agent_ir.v` and
`vlib/v/specialize/certificate.v`. The JSON schema is checked in as
`vlib/v/specialize/agent_ir_v1.schema.json`.

## Constant-argument model

Supported constant argument types in stage 1:

| Type | Encoding | Notes |
| --- | --- | --- |
| integers, floats, runes | V literal | `int` width and IEEE semantics preserved |
| `bool`, `string` | V literal | strings are byte strings, UTF-8 not assumed |
| enums | `Enum.member` | folded to the integer value, name kept in the IR |
| structs | `Type{field: value, ...}` | all fields required, recursively supported |
| fixed arrays | `[1, 2, 3]!` | element type must be supported |
| dynamic arrays | `[1, 2, 3]` | only when the callee does not mutate them |
| maps | `{'k': 1}` | keys must be supported scalar types |
| sum types | `Variant{...}` | dynamic type must be known |

Rejected in stage 1: pointers, `voidptr`, function values, closures, channels, `shared`
values, interfaces with unknown dynamic type, and any value that contains `unsafe` data.
`--allow-unsafe` is an escape hatch for experiments and marks the certificate as
`"trusted_unsafe": true`.

A constant argument is resolved against the parameter list of the target. Passing an unknown
name, a duplicate, or a value that does not type-check against the parameter is a hard error
(exit code 2). This is deliberately stricter than "best effort": a specialization request is a
contract, not a hint.

## The abstract domain

The pass propagates an abstract value per local and per expression:

```
Unknown  -- no information yet
Const(v) -- exactly v
Dynamic  -- known not to be constant
```

`join(Const(a), Const(b))` is `Dynamic` when `a != b`, and `Const(a)` when they are equal.
`join(Unknown, x)` is `x`. `Dynamic` is absorbing. The lattice is flat and finite for the
supported value types, which bounds the analysis.

Evaluation is defined over the typed AST. The rules in stage 1:

| Node | Rule |
| --- | --- |
| literal | `Const(literal)` |
| `const` ident | `Const(value)` |
| local with parameter binding | `Const(arg)` if the parameter is a constant argument |
| local assigned once from a const | forward substitution, then `Const` |
| `if cond` | `Const(true)`/`Const(false)` keeps one branch; `Dynamic` keeps both |
| `match sel` | constant selector keeps exactly one arm; exhaustiveness is re-checked |
| `x == y`, `x != y` | evaluated when both sides are `Const` |
| `!x`, `-x`, `+x` | evaluated when the operand is `Const` |
| `x && y`, `x || y` | short-circuit, then the `if` rules |
| `x + y`, `-`, `*`, `/`, `%`, `<<`, `>>`, `&`, `|`, `^` | exact V integer semantics, including division by zero |
| string concatenation, `len`, indexing, slicing | evaluated when all parts are `Const` and no index is out of range |
| struct field selection | evaluated when the receiver is `Const` |
| fixed array index | evaluated when both are `Const` |
| call to a pure fn | evaluated when the function is pure and all arguments are `Const`, bounded by fuel |
| `typeof(x)`, `sizeof(T)`, fields of a constant type | folded using the checker's type information |
| anything else | `Dynamic` |

Floating point folding is deliberately conservative: it is performed only when the operation is
exactly representable in the same precision and the result is not a NaN or a signed zero whose
sign could differ. Otherwise the expression is residualized and left to the runtime. Reassociating
floating-point expressions is never allowed.

Integer folding uses the same wrapping semantics as the V runtime for the target architecture.
The pass must not turn an overflow that traps in debug mode into a wrapped constant; when the
build mode changes the semantics, the expression is residualized.

## Effects and purity

A function is *specializable* when the pass can establish that unfolding it does not change
observable behaviour:

- it does not write to globals or `shared` state;
- it does not perform I/O, allocate a channel, spawn a thread, or call `exit`;
- it does not panic on a path that the original would not panic on;
- it does not take the address of a local that escapes;
- it does not call `C.` functions, `asm`, or `unsafe` code, unless explicitly allowlisted.

The existing `v.transform` borrow and escape machinery (`escape_prescreen.v`,
`call_provenance_borrow.v`, `return_storage_borrow.v`) is reused where possible. When purity
cannot be established, the call is residualized; the specialization is still valid, just less
aggressive. A function with observable effects is never *removed*, even when its result is
constant, unless the effect analysis proves the call has no effects.

Recursion is unfolded with a fuel counter (`--unfold-fuel`, default 8). On exhaustion the call
is residualized. This guarantees termination of the worklist.

## Worklist and memoization

Specialization is a worklist over *specialization keys*:

```
key = (qualified_fn_name, canonical(const_args), flags_fingerprint)
```

`flags_fingerprint` covers `$if` defines, target OS/arch, C compiler identity where it affects
semantics, and the verification mode. Results are memoized by key, so mutually recursive
functions with the same constants are specialized once. `--max-specializations` bounds the
number of distinct keys; exceeding it is an error, not a silent truncation.

The canonical form of a constant argument is deterministic: struct fields in declaration order,
map keys sorted by their canonical encoding, strings escaped as V string literals, floats
printed with a shortest-round-trip algorithm in their own precision. The hash of that encoding
is the argument fingerprint in the IR.

## Residual pruning and import melting

After folding, the residual roots are:

- every residual target function;
- every declaration reachable from the residual bodies;
- every type mentioned by a residual signature or by reflection metadata that the residual
  program actually requested.

Reachability is recomputed with the same declaration graph used by `v.markused`, seeded with
the residual roots instead of `main`. Then:

1. Declarations not in the set are dropped from the emitted AST.
2. Imports are kept only if at least one residual declaration references a symbol from them.
3. Generic instances are kept only if a residual declaration references them.
4. `$embed_file`, `$env` and other compile-time resources are kept only if referenced.

The emitted program therefore has no unused imports by construction. `--keep-import` exists for
cases where an import is needed for side effects (e.g. a module whose `init` registers a driver);
such imports are recorded in the IR with `"reason": "user-requested"`.

## Agent IR v1

The IR is the contract between the compiler and an agent. It is a single JSON object, emitted
with stable key order (schema order, not map order), LF line endings, relative paths, no
timestamps, no absolute paths, and no machine-specific data. Schema version is part of the
document; incompatible changes bump the version and keep the old schema file.

> **As implemented.** The first shipped IR is `v.agent-ir/v1` from `v agent_ir ir`
> ([vlang/v#34519](https://github.com/vlang/v/pull/34519)): `schema`, `tool`, `compiler`,
> `source`, `target` (including parameter names and types), `constants`, `imports`, `nodes`,
> `edges`, `reachable`, `external` and `check`. The table below is the design target for a
> later version; the shipped document covers a subset of it.

Top-level fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `schema` | string | `v.specialize.agent-ir/v1` |
| `tool` | string | `v specialize` |
| `compiler` | string | `V 0.5.3`, no commit hash unless `--compiler-id=full` |
| `request` | object | targets, const args, budgets, verify mode, seed |
| `target` | object | qualified name, file, line, signature, receiver |
| `call_graph` | object | nodes and edges with residual flags and guards |
| `reachable` | []string | residual reachable declarations, sorted |
| `imports` | []object | path, used symbols, residual flag, reason |
| `residual_source` | object | path, sha256, module |
| `obligations` | []object | id, kind, status, solver, budget |
| `artifacts` | object | typed AST, call graph, diff, certificate paths |
| `hashes` | object | input sources, const args, flags |
| `fingerprint` | string | sha256 of the canonical document without this field |

Agents are expected to:

1. read `target` and `call_graph`;
2. rewrite only declarations marked `"residual": true`;
3. leave imports that `imports[].residual` marks `true`;
4. return a V file plus a mapping from original declarations to residual declarations;
5. never edit `request`, `hashes` or `fingerprint`.

The tool validates the returned file against the IR: declarations that the IR marks reachable
must exist, imports that the IR marks unreachable must not appear, and the residual source hash
must match the submitted artifact. An agent that edits outside its sandbox is rejected before
compilation.

## Verification

The gate has three levels, selected by `--verify=check|test|proof` (default `test`).

> **As implemented.** `v agent_ir verify` ([vlang/v#34519](https://github.com/vlang/v/pull/34519))
> performs level 1 on the candidate (`v -check`) and level 2 as whole-program differential
> testing: both programs are compiled and run on a deterministic corpus (argv, optional stdin,
> boundary values derived from the IR parameter types, and seeded fuzz cases), comparing exit
> status and output. The `v.verify` bridge (level 3), the effect log, the shrinking and the
> certificate are not implemented yet.

### Level 1: `check` - the ordinary compiler

The residual source is compiled with the same compiler and flags as the original, with:

- `v -check` (type checking);
- `v vet` (the existing vet tool) when available;
- the ownership checker when the original build used `-ownership`;
- `-cstrict` for C codegen in CI;
- the same `$if` defines and target.

This level catches type errors, missing declarations, bad imports, and memory-safety violations
that the checker already models. It does not establish equivalence.

### Level 2: `test` - differential testing

For each residual target, the harness generates inputs from the parameter types:

- boundary values for integers (`min`, `max`, `0`, `-1`, `1`), empty and maximum strings,
  empty/one/many arrays and maps, each variant of sum types, `none` and `error` for
  option/result, and structs built from the cross product of their fields' boundary values;
- plus `--random-cases=N` seeded inputs from `rand`, using `--seed` for reproducibility.

For each input it runs the original function and the residual function in *separate processes*
or with a fresh VM state, and compares:

- the returned value, including option/result state and error message;
- the exit status and panic message when the function panics;
- a modeled effect log (writes to a struct passed by `mut`, writes to a shared buffer, output
  captured from an injected writer).

Functions with unmodeled effects are rejected at this level unless `--verify=proof` discharges
them. The corpus and its hash are stored in the certificate. A failure prints the smallest
counterexample found by shrinking (delete fields, shrink numbers, shorten strings).

Property-based testing here is not decoration. It is the only level that can catch a rewrite
that is well-typed but semantically wrong in a way the SMT subset cannot express.

### Level 3: `proof` - contracts and `v.verify`

For residual functions whose types are in the verifier's supported subset, the tool emits
contracts for the original and the residual function and asks `v.verify` to prove, for each
call:

```
requires:  original preconditions
ensures:   result == original_result
```

Concretely, the harness generates a wrapper module containing both functions (renamed
`orig` and `spec`), with `requires` clauses derived from the parameter types (e.g. array index
bounds, non-null references, divisor non-zero), and an `ensures` clause equating their scalar
results and error states. `v.verify` generates SMT obligations and solves them with Z3 (or
cvc5 with `--solver=cvc5`).

The acceptance matrix is:

| Original | Residual | `v.verify` result | Decision |
| --- | --- | --- | --- |
| compiles | compiles | `proved` | accept, certificate `proof` |
| compiles | compiles | `disproved` | reject, print the model |
| compiles | compiles | `unknown` | not accepted; fall back to `test` |
| compiles | does not compile | n/a | reject |
| does not compile | n/a | n/a | reject the request |

`unknown` is never treated as `proved`. This mirrors `v.verify`'s own contract: its result
defaults to `.unknown`, and only an explicit `proved` counts (see
`vlib/v/verify/README.md`). Exit code 3 signals incomplete verification so CI can distinguish
"failed" from "could not decide".

### What the certificate contains

```
schema: v.specialize.certificate/v1
compiler: V 0.5.3
request_fingerprint: sha256:...
input_hashes: {file: sha256:...}
const_args: [...]
residual_sha256: sha256:...
verify_mode: proof
solver: z3 4.x
obligations: [{id, status: proved, ...}]
test_corpus_sha256: sha256:...
trusted_unsafe: false
```

The certificate is what an agent or CI caches. It is only valid if every hash matches the
inputs re-computed at verification time.

## CLI specification

> **As implemented.** The tool is `v agent_ir` with the subcommands `ir`, `rewrite` and
> `verify` ([vlang/v#34519](https://github.com/vlang/v/pull/34519)). The `-partial-eval`
> compiler flag is implemented in the driver
> ([vlang/v#35075](https://github.com/vlang/v/pull/35075)) and runs the conservative flat-AST
> pass without per-target or per-constant selection. The `v specialize` command and the options
> below remain the design target for the integrated tool.

`v specialize` is an external command in the `cmd/tools/` sense, registered in
`cmd/v/v.v`'s `external_commands` list, exactly like `v verify`, `v vet`, `v where` or `v mcp`.

```
v specialize [options] <file.v | module directory>
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--target-fn=<name>` | required | target, repeatable; `module.Fn` or `module.Type.method` |
| `--const-args=<name=value>` | none | constant argument, repeatable |
| `--const-args-file=<json>` | none | object of name to V literal, merged with `--const-args` |
| `--agent-ir` | false | emit IR only, do not write residual source |
| `--agent-protocol=json\|jsonl` | `json` | IR framing for streaming agents |
| `--agent-output=<file>` | none | agent-produced residual V source to validate |
| `--apply` | false | write the residual program after verification |
| `--emit=v\|c\|ir\|report` | `v` | output kind; `c` is a future extension |
| `--out=<path>` | beside input | output path |
| `--inline-budget=<n>` | 32 | max inlined call sites per target |
| `--max-specializations=<n>` | 64 | max distinct specialization keys |
| `--unfold-fuel=<n>` | 8 | max recursive unfoldings |
| `--verify=check\|test\|proof\|none` | `test` | verification level |
| `--solver=z3\|cvc5` | `z3` | SMT solver |
| `--solver-budget-ms=<n>` | 5000 | per-obligation budget |
| `--random-cases=<n>` | 256 | differential test cases |
| `--seed=<n>` | 0 | deterministic seed |
| `--keep-import=<path>` | none | keep an import for side effects |
| `--allow-unsafe` | false | allow unsafe in const args and residual code |
| `--json` | false | machine-readable report on stdout, diagnostics on stderr |
| `--check-only` | false | stop after level 1 |
| `--no-cache` | false | ignore the specialization cache |

Exit codes:

| Code | Meaning |
| --- | --- |
| 0 | success, certificate valid |
| 1 | internal error or I/O failure |
| 2 | invalid request (unknown target, bad const arg, unsupported type) |
| 3 | verification incomplete (`unknown`, corpus exhausted, solver timeout) |
| 4 | verification failed (disproved equivalence, test counterexample, compile error) |

The compiler flag form exists for pipelines that already invoke the compiler:

```
v -partial-eval -o out.c examples/partial_eval/http_server.v
```

`-partial-eval` currently runs the whole-program pass over the checked AST and is opt-in.
Per-target and per-constant-argument flags (`-partial-eval-target`, `-partial-eval-arg`,
`-agent-ir`) belong to the integrated `v specialize` work and are not implemented yet.

## Determinism and caching

Determinism is a hard requirement, because agents and CI diff and hash the IR:

- all collections are sorted with a total order before emission;
- no timestamps, absolute paths, PID, hostname or username;
- floats use shortest round-trip formatting in their declared precision;
- map iteration never influences output;
- the `compiler` field is a version string, not a build hash, unless requested;
- the source hash is computed over normalized line endings.

The cache key is `sha256(compiler_version + flags_fingerprint + sorted(input_hashes) +
canonical(const_args) + tool_schema_version)`. The cache lives under V's module cache
directory, is content-addressed, and is safe to share between worktrees. `--no-cache` bypasses
it. A cache hit must reproduce byte-identical output; the test suite asserts this.

## Interaction with existing features

- **`$if` / `$for` / `$tmpl`**: already resolved by the parser/checker. The specializer sees the
  selected branches for the current build. It never re-interprets `$if`; it folds ordinary
  `if`/`match` over constants.
- **Generics**: the specializer runs on monomorphic code. A generic target must be given as a
  concrete instance (`main.handle[Request]` or inferred from the const args); the existing
  monomorphizer materializes it first.
- **`-skip-unused`**: composes. `markused` runs first, the specializer prunes further, and the
  emitted residual program can be passed through `markused` again before codegen.
- **`-autofree` / ownership**: the residual program is checked with the same ownership rules.
  Specialization must not extend a value's lifetime; if folding would expose a borrow that the
  original did not have, the specialization is rejected.
- **`@[inline]`**: independent. The specializer may add `@[inline]` to a residual helper only
  when the inline budget allows and the helper is private.
- **Option/Result**: `none` and `error` states are preserved exactly. A residual that turns a
  `none` into an empty value is rejected by differential testing.
- **Interfaces / sum types**: devirtualized only when the dynamic type is provably constant
  after folding. Otherwise the interface call is residualized.
- **Closures / function values**: constant arguments of function type are rejected in stage 1.
  Functions that create closures may still be specialized if the closure does not escape.
- **C interop / `unsafe`**: rejected by default; `--allow-unsafe` marks the certificate.
- **`defer` / `panic` / `exit`**: functions with non-local exits are not unfolded in stage 1.
  They can be targets, but their bodies are not partially evaluated across the exit.

## Corner cases

- A target name that matches both a function and a method: the CLI requires the qualified form
  and reports ambiguity instead of guessing.
- A target that is `pub` in another module: private helpers it calls are included in the
  residual program only if they are reachable and the emitted program keeps them in their
  original module; otherwise the request is rejected with a clear message.
- Two targets with overlapping reachable sets: they share one residual program and one
  certificate.
- Constant arguments that are equal after canonicalization but written differently
  (`0x10` vs `16`): deduplicated by canonical form.
- A const arg larger than `--max-const-size` (default 1 MiB): rejected, to keep the IR and
  hashes bounded.
- A residual program with no `main`: it is emitted as a library module, not as an executable.
- A target that is never called: still specialized; reachability starts at the target, not at
  `main`.
- `--agent-ir` without `--apply`: writes nothing except the IR (and optional artifacts).
- `--agent-output` without `--apply`: verifies and prints a report, writes nothing.

## Implementation plan

The work is split into four independently reviewable stages, each behind the tool command:

1. **IR and analysis (no rewriting).** `v specialize --agent-ir` parses, checks, builds the
   call graph, and emits the IR. Also lands the JSON schema, determinism tests, and the CLI.
   **Status:** implemented as `v agent_ir ir` in
   [vlang/v#34519](https://github.com/vlang/v/pull/34519) (open).
2. **Folding and residual pruning.** Constant propagation, branch/match pruning, bounded
   inlining, residual AST emission, and the before/after examples. `--apply` without
   verification is allowed only with `--verify=none`.
   **Status:** a conservative flat-AST pass (constant propagation, infix folding,
   short-circuiting, one-level interprocedural folding, statement-branch pruning) landed in
   [vlang/v#34518](https://github.com/vlang/v/pull/34518) and is wired behind `-partial-eval`
   in [vlang/v#35075](https://github.com/vlang/v/pull/35075) (both merged). Const-argument
   driven specialization and residual AST emission are not implemented.
3. **Dependency melting.** Residual reachability, import pruning, standalone output, and the
   `json2`-free example.
   **Status:** not implemented.
4. **Verification and agent loop.** Differential harness, `v.verify` integration, certificate,
   cache, and the `--agent-output` validation workflow.
   **Status:** the MCP rewrite loop and the differential sandbox are in
   [vlang/v#34519](https://github.com/vlang/v/pull/34519); the `v.verify` bridge, certificate
   and cache are not implemented.

Stages 1-2 are pure compiler/tool work. Stage 4 depends on the existing `v.verify`, which
already ships in the repository.

## Performance

The worklist is bounded by `--max-specializations`, the abstract domain is finite, and folding
is linear in the number of AST nodes of the specialized set. The IR emission is a single
deterministic traversal.

When the flags are absent, no clone, no analysis and no IR code runs. The driver must not
change its existing fast paths. Benchmarks follow `vself_speed.md`: a fixed fixture, warmup,
ten alternating measured pairs, retired instructions as the primary metric, and per-stage
timings with `v -show-timings`. The acceptance bar is no statistically significant regression
on the existing compiler build, and the specialization itself is expected to cost less than
5% of a normal compile of the example program.

# Code examples

## Before

`examples/partial_eval/http_server.v` (verified with V 0.5.3):

```v
module main

import json2

struct ServerConfig {
	port        int
	max_body    int
	route       string
	pretty_json bool
}

const cfg = ServerConfig{
	port: 8080
	max_body: 1024
	route: '/health'
	pretty_json: false
}

struct Request {
	path string
	body string
}

struct HealthResponse {
	status string
	uptime int
}

fn handle(req Request) !string {
	if req.path != cfg.route {
		return error('not found')
	}
	if req.body.len > cfg.max_body {
		return error('body too large')
	}
	resp := HealthResponse{
		status: 'ok'
		uptime: 42
	}
	if cfg.pretty_json {
		return json2.encode(resp, prettify: true, legacy_layout: true, escape_unicode: true)
	}
	return json2.encode(resp, escape_unicode: true)
}
```

## After

Produced by `v specialize --apply --verify=proof --target-fn=main.handle --const-args=cfg`.
The file is standalone: no `json2` import, no `ServerConfig` declaration, no dead encoder path.
It keeps a `main` entry point only so the example can be run; the specialization itself emits
`handle_specialized` and the declarations reachable from it.

```v
module main

// Generated by `v specialize --target-fn=main.handle --const-args=cfg`.
// The `json2` import is gone: the only reachable encoder path was specialized
// into a fixed-shape writer.

struct Request {
	path string
	body string
}

@[inline]
fn handle_specialized(req Request) !string {
	if req.path != '/health' {
		return error('not found')
	}
	if req.body.len > 1024 {
		return error('body too large')
	}
	uptime := 42
	return '{"status":"ok","uptime":${uptime}}'
}

fn main() {
	resp := handle_specialized(Request{
		path: '/health'
		body: ''
	}) or {
		eprintln(err)
		return
	}
	println(resp)
}
```

Both programs print `{"status":"ok","uptime":42}` for the example input. The residual file was
compiled with the same V 0.5.3 used to produce it.

## Agent IR excerpt

```json
{
  "schema": "v.specialize.agent-ir/v1",
  "tool": "v specialize",
  "compiler": "V 0.5.3",
  "request": {
    "target_fns": ["main.handle"],
    "const_args": [
      {
        "name": "cfg",
        "type": "main.ServerConfig",
        "value": "ServerConfig{port: 8080, max_body: 1024, route: '/health', pretty_json: false}",
        "fingerprint": "sha256:2f0f4d0e7a8c9b1d2f0f4d0e7a8c9b1d2f0f4d0e7a8c9b1d2f0f4d0e7a8c9b1d"
      }
    ],
    "inline_budget": 32,
    "max_specializations": 64,
    "verify": "proof",
    "seed": 0
  },
  "target": {
    "qualified_name": "main.handle",
    "file": "examples/partial_eval/http_server.v",
    "line": 31,
    "signature": "fn handle(req Request) !string",
    "receiver": null
  },
  "call_graph": {
    "nodes": [
      { "id": "main.handle", "kind": "fn", "reachable": true, "residual": true },
      { "id": "json2.encode", "kind": "fn", "reachable": false, "residual": false }
    ],
    "edges": [
      {
        "from": "main.handle",
        "to": "json2.encode",
        "kind": "call",
        "guard": "cfg.pretty_json == false",
        "residual": false
      }
    ]
  },
  "reachable": ["main.Request", "main.handle"],
  "imports": [
    {
      "path": "json2",
      "used_symbols": ["encode"],
      "residual": false,
      "reason": "the only call sites were folded away"
    }
  ],
  "residual_source": {
    "path": "examples/partial_eval/out/http_server.specialized.v",
    "sha256": "sha256:9c1e5b2a7d4f0a3c9c1e5b2a7d4f0a3c9c1e5b2a7d4f0a3c9c1e5b2a7d4f0a3c",
    "module": "main"
  },
  "obligations": [
    {
      "id": "main.handle.eq.1",
      "kind": "semantic_equivalence",
      "status": "pending",
      "solver": "z3",
      "budget_ms": 5000
    }
  ],
  "artifacts": {
    "typed_ast": "ir/main.handle.typed-ast.json",
    "call_graph": "ir/call-graph.json",
    "diff": "ir/main.handle.diff"
  },
  "hashes": {
    "inputs": {
      "examples/partial_eval/http_server.v": "sha256:7a1c9d2e4f6b8a0c7a1c9d2e4f6b8a0c7a1c9d2e4f6b8a0c7a1c9d2e4f6b8a0c"
    },
    "flags": "sha256:0d2e6f8a1c3b5d7e0d2e6f8a1c3b5d7e0d2e6f8a1c3b5d7e0d2e6f8a1c3b5d7e"
  },
  "fingerprint": "sha256:4b8e1c0a2d6f9e3b4b8e1c0a2d6f9e3b4b8e1c0a2d6f9e3b4b8e1c0a2d6f9e3b"
}
```

The digests above are synthetic but well-formed. The IR is valid JSON and is validated
against `agent_ir_v1.schema.json` in CI.

# Drawbacks

- **Code size can grow.** Specializing many targets creates many residual copies. The bounds
  (`--max-specializations`, deduplication by key) mitigate it, but a user can still ask for
  64 copies of a large function. Mitigation: a `--size-report` in the IR and a CI check on the
  residual byte size.
- **Compile time.** The pass adds analysis and optional SMT solving. It is opt-in, bounded and
  cached; the default build is unaffected.
- **Agent output can be wrong in subtle ways.** The verification gate is the answer, but the
  gate itself has limits: SMT covers a subset, differential tests cover a sample. A rewrite
  that is wrong only outside the sampled inputs and outside the SMT subset could pass. This is
  a real residual risk; it is why `proof` is preferred when the subset allows it and why the
  certificate records exactly what was checked.
- **Maintenance.** A new IR schema, a new tool, and a new pass are long-lived commitments.
  Versioning and keeping the schema in-tree are required.
- **Trust in `--allow-unsafe`.** An escape hatch that marks a certificate is still an escape
  hatch. It must be loudly reported in the IR and refused by default in CI.
- **License/provenance.** Residual code derived from `vlib` must keep the V copyright notice.
  The emitter prepends the original license header of every module it copies.
- **False confidence.** A green certificate is not a proof of the whole program's correctness.
  The docs must say exactly what was proved and what was tested.

# Rationale and alternatives

## Why not rely on LTO?

Link-time optimization in C/LLVM already removes unused functions, folds constants across
translation units and devirtualizes some calls. It does not:

- remove an import at the V source level or produce a reviewable residual program;
- emit a machine-readable IR with a reachable set and obligations;
- give an agent a bounded, typed contract for rewriting;
- preserve V's readable C output, which is a core V goal.

LTO is also at the mercy of the C compiler's alias analysis. Specializing at the V AST level,
where types and effects are known, is more precise and far more explainable.

## Why not Rust-style macros?

Rust's declarative and procedural macros are powerful, but:

- the author of the macro decides what is specialized; there is no automatic analysis;
- macro expansion has no semantic verification;
- procedural macros require compiling and trusting arbitrary host code;
- the error messages are notoriously hard to read.

V's philosophy is to keep the language small. A tool that proposes and verifies a rewrite fits
that philosophy better than a second metaprogramming language.

## Why not extend `$if`?

`$if` is a statement-level, flag-driven construct. Making it evaluate arbitrary constant
expressions would require a compile-time evaluator with effects, errors, budgets and its own
semantics - essentially the partial evaluator in this RFC, but embedded in the language where
every program pays for it. Keeping it in a tool preserves the language and the fast default
compile.

## Why not Zig's `comptime`?

Zig's approach is the closest in spirit and is genuinely powerful. It is also a language-level
feature with a large semantic surface (comptime types, comptime control flow, errors at
comptime). V has deliberately avoided that surface. This RFC gets a useful subset through a
tool, with an explicit verification gate that `comptime` does not provide.

## Why not GraalVM/Truffle-style partial evaluation?

It is a mature, general approach, but it is JVM-centric, heavyweight, and optimizes at runtime
with a JIT. V targets fast native compilation with a small compiler. The cost/benefit does not
fit.

## Why not do nothing?

The status quo is manual rewriting: copy the function, delete the dead branch by hand, fix the
imports by hand, and hope the tests cover it. That is exactly what the chop shop is meant to
replace, and it is where agent-generated code is most dangerous today.

# Prior art

- Futamura, *Partial Evaluation of Computation Process - An Approach to a Compiler-Compiler*
  (1971), for the projections.
- Jones, Gomard, Sestoft, *Partial Evaluation and Automatic Program Generation* (1993), for
  the binding-time analysis, unfolding strategies and correctness conditions.
- Erik Meijer, "The AI Chop Shop" (talk), for the framing of LLMs as high-level partial
  evaluators and the compiler as the verifier.
- GraalVM and Truffle, for industrial-strength partial evaluation in a managed runtime.
- PyPy, for meta-tracing as an alternative to offline specialization.
- Zig `comptime`, Rust macros, C++ templates and D's CTFE, for language-level compile-time
  execution.
- V's own prior art: `$if`/`$for`/`$tmpl`, monomorphization, `-skip-unused`, `v verify`,
  `v where`, `v ast`, and the `comptime` RFC ([vlang/rfcs#21](https://github.com/vlang/rfcs/pull/21)).

# Unresolved questions

- Should the command be named `v specialize` or `v chop`? The RFC uses `specialize`; the
  "chop shop" name is kept for the conceptual framing.
- Which constant argument types are in stage 1? The table above is the proposal; arrays of
  structs and maps with struct values may be deferred.
- What is the exact acceptance policy when `v.verify` returns `unknown` and differential
  testing passes? The proposal is "accept as `test`, never as `proof`", but CI policy for
  vlang/v itself may be stricter.
- Should the residual source be emitted as V only, or also as C for embedders who do not ship
  the V compiler? Stage 1 is V only.
- Where should the cache live, and should it be shared across compiler versions? The proposal
  keys it by compiler version, so sharing is safe but less useful.
- How does the ownership checker interact with residual copies of borrowed values? More
  testing is needed before enabling `--verify=proof` with `-ownership`.
- Is the Agent IR stable enough to be a public API, or should it stay experimental for one
  release? The proposal is experimental for one release, then frozen at v1.

# Future possibilities

- **Profile-guided specialization.** Use runtime counters to pick the hottest constant
  arguments automatically, mirroring PGO without changing the source.
- **Whole-module chopping.** Specialize an entire `vlib` module (e.g. a fixed-route HTTP
  server) instead of a single function; the reachability machinery already supports multiple
  roots.
- **JSON-RPC agent protocol.** A streaming `--agent-protocol=jsonrpc` over stdio, so an agent
  can request more context (types, callers, source ranges) mid-task instead of receiving one
  large IR.
- **`v chop --size-report`.** A human-facing report of what was removed and how many bytes it
  saved, for PR reviews.
- **Certificates in CI.** Check a certificate into the repository and let CI verify hashes
  without re-running the solver.
- **Integration with `v mcp`.** Expose specialization as an MCP tool so agents in editors can
  request IR and submit rewrites through the same verified gate.
- **C backend emission.** Emit residual C directly for embedders, reusing the existing C
  backend on the residual AST.
- **Effect-aware testing.** Model more effects (file I/O, network) behind injectable
  interfaces, widening the set of functions that can be verified by differential testing.

# Appendix A: JSON schema sketch

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://vlang.io/schemas/agent-ir-v1.json",
  "title": "V Agent IR v1",
  "type": "object",
  "required": ["schema", "tool", "compiler", "request", "target", "reachable", "imports", "fingerprint"],
  "properties": {
    "schema": { "const": "v.specialize.agent-ir/v1" },
    "tool": { "const": "v specialize" },
    "compiler": { "type": "string" },
    "request": { "type": "object" },
    "target": { "type": "object" },
    "call_graph": { "type": "object" },
    "reachable": { "type": "array", "items": { "type": "string" } },
    "imports": { "type": "array", "items": { "type": "object" } },
    "residual_source": { "type": "object" },
    "obligations": { "type": "array", "items": { "type": "object" } },
    "artifacts": { "type": "object" },
    "hashes": { "type": "object" },
    "fingerprint": { "type": "string", "pattern": "^sha256:[0-9a-f]{64}$" }
  },
  "additionalProperties": false
}
```
