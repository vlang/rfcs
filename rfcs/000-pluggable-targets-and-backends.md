- Topic Name: pluggable_targets_and_backends
- Start Date: 2026-12-19
- RFC PR: [vlang/rfcs#00000](https://github.com/vlang/rfcs/pull/00000)
- V Issue: [vlang/v#35055](https://github.com/vlang/v/issues/35055)

# Summary

Let a V program describe a platform the compiler does not know and supply the
code generation for it, without forking the compiler.

The proposal is three independent, versioned contracts that can be adopted
separately:

1. **A target manifest** - platform facts as data (OS, architecture, data
   model, libc mode, entry point, linker script, file families, backend name).
2. **A platform module** - program-included V code that provides the runtime
   surface (`_start` or `main`, panic, allocation, syscalls, TLS, atomics).
3. **A backend** - one of: the existing C backend used as an IR, an external
   tool consuming a versioned IR over a small CLI protocol, or an in-process V
   module registered in the on-demand compiler build that already exists for
   non-C backends.

Freestanding is then a *profile* of a target (`libc: none`, a platform
module, entry ownership, a linker script, no GC), not a separate mechanism.

# Motivation

Today, supporting a new platform means patching the compiler. The knowledge
is spread over hardcoded tables and per-OS runtime directories: the target
table in `vlib/v/pref/os_targets.v` (`known_arch_names`, `known_backend_suffixes`,
`os_is_target_of`), the backend dispatch in `vlib/v/driver/driver.v`, the
backend modules under `vlib/v/gen/`, and the per-OS bare runtime under
`vlib/builtin/*_bare/`. `-freestanding` works only for the OS list compiled
into the driver, and `-bare-builtin-dir` is accepted only together with
`-freestanding` or `-syscalls`.

The use cases this blocks:

- **A board or chip.** A vendor or hobbyist wants V on a microcontroller with
  its own startup, linker script and memory map. Related upstream work:
  #33735 (Cortex-M startup) and #34320 (`_start` ownership).
- **A new OS or RTOS.** A kernel or unikernel built with V, with its own
  syscall ABI. Vinix is the existing proof that this is a real use case.
- **A new ISA.** Research, teaching, or a vendor architecture where a
  backend exists but the compiler cannot describe it.
- **A backend experiment.** A student or researcher writes a code generator
  and wants to plug it in without owning a compiler fork.
- **Downstream products.** A company ships V with a private target; today
  that is a permanent fork with permanent merge pain.

The target platform is by definition unknown to the compiler, so no amount of
hardcoding can cover it. The compiler needs a *stable extension surface*
instead.

# Guide-level explanation

Three new concepts, each usable on its own:

## 1. Target manifest

A JSON file that describes a platform:

```json
{
  "schema": 1,
  "name": "cortex-m7",
  "os": "none",
  "family": "bare",
  "arch": "arm32",
  "triple": "thumbv7em-none-eabi",
  "aliases": ["cortex_m7"],
  "data_model": { "pointer": 4, "long": 4, "int": 4, "char_signed": false },
  "endian": "little",
  "float_abi": "soft",
  "libc": "none",
  "threads": false,
  "object_format": "elf",
  "entry": "_start",
  "linker_script": "boards/cortex_m7/link.ld",
  "platform_dir": "boards/cortex_m7",
  "backend": "c"
}
```

Used as:

```sh
v -target boards/cortex_m7.target.json src/main.v
v -target boards/cortex_m7.target.json -dump-target src/main.v
```

`-dump-target` prints the resolved specification (manifest merged with
command-line overrides and defaults) and exits. Unknown OS or architecture
names are accepted only when a manifest supplies them; without one the
existing refusal behavior is unchanged.

## 2. Platform module

A directory of V files implementing a documented runtime trait. For a
freestanding target this is the analogue of `vlib/builtin/linux_bare/`, but
owned by the program:

```
boards/cortex_m7/
  start.v          # _start or main, stack setup, call main
  runtime.v        # panic, exit, TLS stubs
  allocator.v      # alloc / free or a bump allocator
  syscalls.v       # optional; empty for bare metal
  atomics.c.v      # optional; C-level primitives
```

Selected with `-platform <dir>` (or the manifest's `platform_dir`). A contract
test compiles a fixture that must define every symbol required for the declared
libc mode, and the compiler reports each missing symbol by name.

## 3. Backend

Three ways to provide code generation, in increasing order of effort:

```sh
v -target my.json -b c ...              # C as IR (today's backend)
v -target my.json -b ext:./mybackend ... # external tool over a versioned IR
v -target my.json -backend-source ./be  # in-process V module
```

The external protocol is deliberately small: the compiler writes an IR file and
a target JSON file into a temporary directory, runs the backend command with
`--ir`, `--target`, `--emit`, `--out`, and validates the artifact it produces.
Any language can implement it.

The in-process registry is for backends that want the compiler's internal AST
and SSA directly. It is compiled into an on-demand cached compiler, the same
mechanism the compiler already uses to build non-C backends when requested.

## Profiles

`freestanding` is a named profile: `libc: none`, `gc: none`, platform module
required, entry owned by the target, linker script expected, `threads: false`
unless declared. A manifest can name a profile instead of spelling every field:

```json
{ "schema": 1, "name": "myboard", "profile": "freestanding", ... }
```

A target with `libc: "hosted"` needs no platform module and can reuse the host
runtime, exactly as `-os cross` does today.

# Reference-level explanation

## Resolution order

One resolve step, in this order (later wins):

1. Host defaults (`pref.host_target()`).
2. Built-in target knowledge (`vlib/v/pref/os_targets.v`, unchanged).
3. `v.mod` fields (`backend`, and new target fields).
4. Target manifest from `-target`.
5. Explicit CLI flags (`-os`, `-arch`, `-b`, `-cc`, `-freestanding`, ...).

An empty `-os`/`-arch` pair means host. An alias resolves to its canonical name.
An unknown name is an error that lists the known names, unless a manifest
supplied it. This mirrors the "one resolve step" discipline already discussed
in #32356.

## Manifest schema v1

Required: `schema`, `name`, `os`, `arch`. Everything else has a default.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `schema` | int | - | Must be 1 for this RFC |
| `name` | string | - | Unique target name |
| `os` | string | - | OS name; may be unknown to the compiler |
| `family` | string | `os` | `bare`, `unix`, `windows`, ... |
| `arch` | string | host | Architecture name |
| `triple` | string | derived | Canonical triple |
| `aliases` | []string | `[]` | Accepted spellings |
| `data_model` | object | host | `pointer`, `long`, `int`, `char_signed` |
| `endian` | string | `little` | `little` or `big` |
| `float_abi` | string | `hard` | `hard`, `soft`, `softfp` |
| `libc` | string | `hosted` | `hosted`, `none`, `custom` |
| `threads` | bool | `true` | Thread support |
| `object_format` | string | `elf` | `elf`, `macho`, `coff`, `raw` |
| `entry` | string | `main` | Entry symbol |
| `linker_script` | string | `` | Path, relative to the manifest |
| `platform_dir` | string | `` | Path, relative to the manifest |
| `backend` | string | `c` | Backend name or `ext:<cmd>` |
| `profile` | string | `` | Named preset, e.g. `freestanding` |
| `preludes` | []string | `[]` | `-custom-prelude` entries |
| `defines` | []string | `[]` | Additional `-d` values |
| `suffixes` | []string | `[]` | File-suffix families claimed |

Validation rules: unknown keys are errors in v1 (forward compatibility is
handled by bumping `schema`); relative paths resolve against the manifest
directory; a manifest may not override `vlib/` builtin files, only add.

## Source selection

The existing file families (`.c.v`, `.js.v`, `.native.v`, `.wasm.v`,
`_windows.c.v`, `_nix.c.v`, `_default.c.v`, `_d_flag.v`) stay. A manifest can
claim a new family via `suffixes` (for example `.myboard.v`), and the platform
directory is added as a source root. The selection order is: explicit input,
platform module, backend family, OS family, generic.

## Platform contract

The trait is defined as a list of required declarations per libc mode:

- `libc: none`: entry point (unless `entry` names a compiler-provided one),
  `panic`, `exit`, allocation (`malloc`/`free` or opt-out with `-noalloc`),
  `memcpy`/`memset`/`memmove`, `v_bare_tls_init` (may be a no-op), initializers
  hook.
- `libc: custom`: the same, minus the functions the custom libc provides,
  declared by a `provides` list.
- `libc: hosted`: nothing required; the module may override individual
  functions.

Entry ownership follows #34320: the C generator owns `_start` when the target
is freestanding, and a platform module can opt out (`v_bare_no_startup`) to
provide its own, which is required for microcontrollers whose vector table
points at `Reset_Handler`.

Compatibility: `-freestanding`, `-syscalls`, `-bare` and `-bare-builtin-dir`
keep their current meaning. A target manifest with `profile: freestanding`
sets the same internal defines. `-bare-builtin-dir` becomes a special case of
`-platform` and keeps working.

## Backend contract

### C as IR

The compiler generates C as today (`-o out.c`), then the program's command is
invoked with `--c out.c --target target.json --emit object|exe --out result`.
This works today with no new backend protocol and is the recommended first
step for a new target.

### External backend protocol

IR v1 is a text format, line-oriented, with a versioned header:

```
v-ir 1
target <name>
module <name>
fn <name>(<params>) <ret>
  ...
```

Two IR levels are defined in v1:

- `ssa` - the existing serialized SSA form, architecture-neutral.
- `c` - generated C.

The compiler writes `input.ir` and `target.json` into a temp directory and runs:

```
<command> --ir input.ir --ir-level ssa --target target.json --emit object --out output.o
```

The backend exits 0 and writes exactly one artifact of the requested kind.
The compiler validates the artifact (existence, non-empty, object format by
magic) before linking. Stderr is forwarded. A non-zero exit is a compilation
error that names the backend and preserves its output.

### In-process backend

A V interface in a new `vlib/v/backend` module:

```v
pub interface Backend {
    name() string
    supports(target pref.Target) bool
    generate(ctx &Context) !Artifact
}
```

Registration is a generated list, not runtime reflection: `-backend-source
<dir>` adds the directory to an on-demand compiler build (the mechanism
already used for non-C backends), and the build generates a registry file that
imports the backend module and adds it to the list. The compiler cache key
includes the backend source hash. The backend runs in the compiler process, so
it is only enabled by the explicit flag.

## Security model

A target manifest is data and cannot execute code. A platform module and a
backend are code. The rules:

- A backend or platform module from outside `vlib/` requires an explicit flag
  (`-b ext:`, `-backend-source`, `-platform`).
- No automatic download or execution from a manifest.
- Paths in a manifest may not escape the manifest directory unless absolute
  and explicitly allowed.
- The compiler prints which program it is about to run under `-v`.

## Versioning

The manifest `schema`, the IR header `v-ir 1`, and the backend interface each
carry a version. A mismatch is an error naming both versions. The contracts are
experimental until the RFC is active and documented as stable in `doc/`.

## Relationship to existing work

- #32356 owns triples, toolchains and sysroots. This RFC consumes a toolchain
  but does not select or download one.
- #34320 owns `_start` generation. This RFC defines who provides the entry and
  reuses that ownership rule.
- #34479 (pure-V runtime) is the natural source of a libc-free runtime for
  `libc: none` targets.
- The existing `v.mod` `backend:` field is step 3 of the resolution order.

## Test plan

- Unit tests for manifest decode, validation and resolution.
- Golden `-dump-target` outputs for built-in and custom targets.
- A contract test for the platform trait, with a deliberately missing symbol.
- A reference external backend (a small V program) run against a conformance
  corpus: hello world, arithmetic, structs, arrays, strings.
- A demo in-process backend that emits C, registered through
  `-backend-source`.
- A QEMU bare-metal example for the platform contract (Linux CI only).
- Refusal tests: unknown target without manifest, bad schema, escaping path,
  backend exit code, malformed artifact.

# Drawbacks

- **Surface area.** Three contracts are three things to keep compatible. The
  RFC mitigates this by versioning each one separately and keeping v1 small.
- **Support burden.** Issues from unknown targets will be hard to reproduce.
  The contract test and the resolved-spec dump are the debugging tools.
- **Security.** Compiling program-supplied code into the compiler is a
  supply-chain risk. It is opt-in, but users may not treat it that way.
- **Fragmentation.** Private targets may not contribute fixes upstream.
- **Incomplete ABI coverage.** The manifest describes widths, but calling
  conventions, struct layout rules and atomics are deeper. v1 admits that the
  C backend is the practical route for unusual ABIs.

# Rationale and alternatives

- **Fork the compiler per target** (status quo): works, but every fork pays
  the merge cost forever and cannot share fixes. Rejected as the only option,
  kept as the escape hatch.
- **Hardcode more targets upstream**: does not scale to long-tail hardware and
  cannot cover private targets. Kept for popular targets.
- **Only C as IR**: simplest, and recommended first, but a C-level backend
  cannot reach the native backend work (SSA/MIR) or test machine-code ideas.
  The external SSA level solves that with one more format.
- **Dynamic library plugins**: the compiler is often built as a single
  executable, ABI stability across V versions would be painful, and dlopen is
  a bigger security surface than an explicit build. Deferred.
- **Rust-style JSON target spec only** (no backend extensibility): solves
  platform description but not the "include code that compiles it" half of the
  request. Adopted as contract 1, extended with 2 and 3.
- **One monolithic plugin API**: targets, runtime and codegen change at
  different rates; coupling them forces every board port to own a backend.
  Rejected in favor of three contracts.

# Prior art

- **Rust**: JSON target specifications (`--target mytarget.json`), separate
  codegen backends (`rustc_codegen_*`, `-Z codegen-backend`), and
  `#![no_std]` with a `#[panic_handler]`. The closest overall model.
- **LLVM**: `Target`/`TargetMachine` registration, and out-of-tree targets.
- **GCC**: target backends in-tree, plugin hooks for extensions.
- **Zig**: built-in target list, cross compilation by default, custom targets
  via triples; the toolchain model is what #32356 pursues.
- **Go**: new ports require compiler changes (`GOOS`/`GOARCH` families);
  a counter-example for extensibility.
- **TinyGo**: owns LLVM targets and board definitions as data.
- **QBE**: a small documented IR, a good model for "backend as separate tool".
- **Cranelift**: clean machine abstraction, useful for the in-process API.
- **SDCC / vendor C toolchains**: long-tail microcontroller support done by
  forking; shows the demand this RFC addresses.
- **PlatformIO / Arduino cores**: board descriptions as data, which supports
  the manifest-first ordering.
- **Vinix**: an OS written in V, proof that libc-less and custom-ABI targets
  are real.

# Unresolved questions

- Manifest format: JSON now, TOML or a V struct later?
- Which IR level ships first for external backends: C or SSA?
- Is the in-process `Backend` interface public API, or internal until proven?
- Naming: `-target` vs `-target-spec`, `-platform` vs extending
  `-bare-builtin-dir`.
- Where platform modules live: inside each project, or a registry in `vlib`?
- How the manifest coordinates with #32356's toolchain selection.
- How CI can test unknown hardware without emulators.

# Future possibilities

- A board/target registry analogous to a package registry, with manifests as
  the package format.
- Managed toolchain and sysroot resolution via #32356.
- WASI and wasm target descriptions.
- Sandboxing external backends (no network, restricted filesystem).
- Debug information (DWARF) as a declared target capability.
- Editor integration: `-dump-target --json` for tooling.
- Moving the remaining hardcoded tables into manifests once the contracts
  prove stable.
