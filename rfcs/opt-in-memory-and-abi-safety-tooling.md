- Topic Name: `opt-in-memory-and-abi-safety-tooling`
- Start Date: 2026-12-25
- RFC PR: [vlang/rfcs#00000](https://github.com/vlang/rfcs/pull/00000)
- V Issue: [vlang/v#00000](https://github.com/vlang/v/issues/00000)

# Summary

Adopt five opt-in, non-breaking safety and ABI tooling features inspired by the
H programming language (`hlangdev/h-lang`): a `memory` declaration in `v.mod`
with strict dependency checks, a `-strict-arena` escape checker, signed semantic
build certificates (`v cert`), static C-ABI layout/diff MCP tools, and an
optional-boolean narrowing consistency fix. A prototype implementation is in
[vlang/v#36085](https://github.com/vlang/v/pull/36085).

# Motivation

V already has `@[noalloc]`, `vlib/arena`, `-gc none`, `-freestanding`, `v mcp`,
and `vpm` checksums. What is missing is a way to state and verify *memory
intent across module boundaries* and to give agents and build systems
machine-checkable evidence about it:

1. A no-GC application can silently pull in a dependency that allocates with
   the GC, because `v.mod` has no field for a module's memory model.
2. `vlib/arena` documents that values allocated in an arena dangle after
   `reset()` or `free()`, but relying on documentation alone lets pointers
   escape into globals, fields, longer-lived locals, or spawned threads.
3. Checksums and SBOMs attest *what bytes* were built, not *which safety
   obligations the compiler discharged* for those bytes.
4. Agents inspecting C ABI compatibility across targets currently have no
   read-only tool that compares struct layouts without cross toolchains.

None of these require new syntax or breaking changes; all can be opt-in.

# Guide-level explanation

## `memory` in `v.mod`

A module may declare its memory model in `v.mod`:

```text
Module Name: my_nogc_app
Version: 0.1.0
memory: 'none'
```

Valid values are `gc`, `none`, `nogc`, and `freestanding`; an omitted field
means `unspecified`. `v pm memory [--strict-memory] [dir]` prints a table of
the root module and its local dependencies, and in strict mode exits non-zero
when a `none`/`nogc`/`freestanding` root depends on a module declaring `gc` or
no model at all. A `gc` or `unspecified` root accepts any dependency.

## `-strict-arena`

Passing `-strict-arena` enables compile-time rejection of arena-derived values
that outlive their scope:

```v
import arena

fn bad() &u8 {
	mut a := arena.new(arena.Config{})
	defer { a.free() }
	p := unsafe { a.allocator().calloc(4) }
	return p // strict-arena: `p` escapes its arena scope
}
```

Scalars copied out and explicit heap copies (`clone()`, `to_string()`)
remain valid. The flag is off by default; ordinary builds are
unchanged.

## `v cert`

```sh
v cert keygen -o release.key
v cert emit -o release.vcert.json --key release.key --memory freestanding \
    --target windows-amd64 --artifact build/app.exe src/
v cert verify release.vcert.json --pubkey release.key.pub --require-sig
```

A certificate records SHA-256 hashes of all sources, a deterministic Merkle
root, artifact hash, memory model, toolchain version, and replayable frontend
obligations (`@[noalloc]` declarations, `-gc none`/freestanding intent).
Verification recomputes hashes and obligations, rejects path escapes, and
verifies the Ed25519 signature when a public key or `--require-sig` is given.

## MCP ABI tools

`v_abi_layout` returns struct size/alignment, field offsets, and `@[export]`
functions for a named target; `v_abi_diff` compares two targets and returns
differing aggregates. Both are read-only and state clearly that they use a
static source-level model, not a cross-compiled binary check. Three audit
prompts (`audit_noalloc_safety`, `verify_c_abi_layout`,
`check_freestanding_compat`) guide agents through the corresponding checks.

# Reference-level explanation

- `vmod.Manifest` gains `memory string`; `vmod` parser validates the four
  values and `vmod` encoder emits the field only when non-empty. The `vpm`
  `memory` command walks local `v.mod` files only and never contacts the
  registry.
- `-strict-arena` inserts a flat-AST intraprocedural taint pass next to the
  existing `check_noalloc_contracts` hooks in `vlib/v/driver/driver.v`.
  Roots are `arena.new`/`try_new`/`temp`/`lifetime_token`, `Arena.alloc*`,
  `Allocator.run`/`enter`, `prealloc` scopes, and allocation methods on bound
  receivers. Sinks are returns from the creating function, globals, stores into
  non-arena-bound fields, closures escaping the scope, and `spawn`. Up to three
  fixpoint iterations cover loops and forward assignments. The pass is
  deliberately intraprocedural; it does not attempt alias or path-sensitive
  proofs.
- `vcert` is a standalone `cmd/tools` binary using `crypto.sha256` and
  `crypto.ed25519`. Its Merkle root is
  `sha256.hexhash(concat(sorted("path\0sha256\0")))` over paths relative to
  the certificate root. Obligation replay is source-level text inspection, so
  it complements rather than replaces compiler verification.
- `cmd/tools/vmcp` registers `v_abi_layout` and `v_abi_diff` as read-only tools
  and three `prompts/list` entries. Layouts are computed from `v.parser` /
  `flat.FlatAst` field declarations with a deterministic target pointer width
  (4 or 8 bytes), natural alignment capped at pointer size, `@[packed]` support,
  and an `unresolved` list for unmodeled types.
- The optional-boolean fix aligns `vlib/v/transform/if.v`
  `post_if_exit_smartcasts` with `vlib/v/types/checker_tail_stmt.v`: an exiting
  `if x == none || !ok { return }` guard guarantees `x != none` on fallthrough,
  so the transformer must emit the same unwrapping context the checker's
  smartcast assumes. Direct `if x == none { return }` behavior and the rule
  that `y := o` keeps `?T` after an `||` guard remain unchanged.

# Drawbacks

- Four new surfaces (`v.mod` field, compiler flag, CLI tool, MCP tools) increase
  the documentation and test matrix.
- `-strict-arena` can report false positives on opaque `voidptr` values and
  interprocedural flows, and requires `no_cache = true` because it reads
  imported function bodies.
- Signed certificates derived from source text are not a cryptographic proof of
  compiler correctness; users could mistake them for formal verification.

# Rationale and alternatives

- Reusing `@[noalloc]` instead of adding `@[nogc]` avoids two competing
  attributes for the same contract.
- Keeping every feature opt-in avoids breaking existing V programs and keeps
  the RFC implementable in small, reviewable PRs.
- A `memory` field in `v.mod` is less expressive than full effect types, but it
  is sufficient for package managers to reject incompatible dependencies
  without annotating every function.
- Alternatives considered: mandatory lifetime annotations (too invasive for
  V's GC model), C-header parsing for ABI diffing (explicitly forbidden by V's
  interop rules), and signing every source file individually (excluded by
  [vlang/rfcs#47](https://github.com/vlang/rfcs/pull/47)).

# Prior art

- **H (`hlangdev/h-lang`)**: `h.toml [memory]` with `--strict-memory`,
  `with_arena` lexical region checks, `--emit-cert` / `verify-cert` with
  `hlc.proof_certificate.v1`, and `hlc mcp` with `hl_diff_abi` and audit
  prompts. H's syntax is Ruby-like (`def ... end`, `mut def`), which V
  intentionally does not adopt.
- **Rust**: lexical lifetimes solve arena escape statically but impose
  annotations incompatible with V's optional GC.
- **V itself**: `@[noalloc]` (`#29567`), `vlib/arena` escape lint (`#32653`),
  `vpm` SHA-256 checksums and SBOM, `v mcp`, and `v verify` provide the
  foundation these features extend.

# Unresolved questions

- Should `v.mod memory` become mandatory for modules published to the VPM
  registry, or remain advisory until the ecosystem adopts it?
- Should `-strict-arena` eventually be enabled by `-gc none` or
  `-d freestanding`, or stay a separate flag?
- Should signed certificates include backend codegen obligations once V's
  native backend emits its own ABI metadata?

# Future possibilities

- Interprocedural arena summaries so helper functions can propagate region
  bounds across module boundaries.
- A `v pm audit` integration that combines memory models, `@[noalloc]`
  contracts, and certificate verification.
- Reusing the static ABI model for automatic `@[export]` C header generation
  alongside the open `v c-api` work (#32658).
