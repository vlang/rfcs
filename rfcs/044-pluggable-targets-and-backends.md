- Topic Name: pluggable_targets_and_backends
- Start Date: 2026-12-19
- RFC PR: [vlang/rfcs#44](https://github.com/vlang/rfcs/pull/44)
- V Issue: [vlang/v#35055](https://github.com/vlang/v/issues/35055)

# Summary

Let a V project describe a platform the compiler does not know, and supply the code generation for
it, without forking the compiler. There are three contracts, and each one is usable without the
others:

1. **A target manifest**: platform facts as JSON data (`-target <file>`).
2. **A platform module**: V code that provides the runtime (`-platform <dir>`).
3. **A backend**: an external program which receives the generated C (`-b ext:<command>`), or a V
   module compiled into the compiler (`-backend-source <dir> -b <name>`).

# Status

The first version of all three contracts has been in V master since 2026-12-26. It is
experimental.

| Contract | Pull requests | Documentation |
| --- | --- | --- |
| Target manifest | [#36407], [#36411] | [doc/targets.md] |
| Platform module | [#36407], [#36411] | [doc/bare_metal.md] |
| External backend | [#36407] | [doc/backends.md] |
| In-process backend | [#36378], [#36366] | [doc/inprocess_backends.md] |

The rest of this text describes what master does, unless it says otherwise. What is not
implemented is listed in [Remaining work](#remaining-work).

# Motivation

Supporting a new platform meant patching tables and runtime directories inside the V repository:
`vlib/v/pref/`, `vlib/v/driver/driver.v` and `vlib/builtin/*_bare/`. A board with its own startup
code and memory map, a new OS or RTOS, a private target of a company, or a backend experiment each
needed a compiler fork. No list inside the compiler can cover platforms that it has never heard
of.

# Guide-level explanation

## A board

`boards/cortex_m7.target.json` describes the platform:

```json
{
  "schema": 1,
  "name": "cortex-m7",
  "os": "none",
  "family": "bare",
  "arch": "arm32",
  "libc": "none",
  "threads": false,
  "entry": "Reset_Handler",
  "linker_script": "cortex_m7/link.ld",
  "platform_dir": "cortex_m7",
  "defines": ["cortex_m7"]
}
```

Paths are relative to the directory of the manifest, here `boards/`. The platform module is in
`boards/cortex_m7/`: V files in `module builtin` with the vector table, `Reset_Handler`, the
output and exit hooks, and an allocator. `examples/bare_metal/cortex_m/` in the V repository is a
complete one.

```sh
v -target boards/cortex_m7.target.json -dump-target
v -target boards/cortex_m7.target.json -enable-globals -o firmware.c src/main.v
```

`-dump-target` prints the manifest with its defaults filled in, and exits. `-enable-globals` is
needed because this platform module declares `__global`s. To link the firmware, use
`-o firmware.elf`, and pass the cross compiler with `-cc`, `-cflags` and `-ldflags`. Add
`-target-libc-headers` if its toolchain has its own C headers, such as newlib.

`-target` takes the path of a manifest file, not a triple as in clang or Zig. A target that the
compiler knows needs no manifest: use `-os` and `-arch`.

## A backend

```sh
v -b ext:./mybackend -cc gcc main.v          # external program, receives C
v -backend-source ./mybackend -b demo main.v # V module inside the compiler
```

# Reference-level explanation

## Target manifest, schema 1

`schema`, `name`, `os` and `arch` are required. These fields have an effect:

| Field | Default | Effect |
| --- | --- | --- |
| `schema` | - | Must be `1` |
| `name` | - | Names the target in messages |
| `os`, `arch` | - | The target; an unknown pair needs a platform module |
| `data_model.pointer` | from `arch`, else host | Pointer size in bytes |
| `endian` | from `arch`, else `little` | `little` or `big` |
| `family` | `os` | For an unknown pair: `target.abi` of an in-process backend |
| `object_format` | `elf` | For an unknown pair: `target.object_format` of the same |
| `libc` | `hosted` | `none` selects the freestanding build, like `-freestanding` |
| `threads` | `true` | `false` adds the define `no_threads`, and nothing else |
| `entry` | linker's own | `-Wl,-e,<entry>` when linking |
| `linker_script` | none | `-Wl,-T,<path>` when linking |
| `platform_dir` | none | The platform module |
| `preludes` | `[]` | V files parsed before the program |
| `defines` | `[]` | Same as `-d` |

`family` and `object_format` do not change the generated C. MSVC and external backends reject a
manifest with `linker_script` or `entry`, when linking.

Master also accepts `backend`, `aliases`, `triple`, `float_abi`, `suffixes`, `data_model.long`,
`data_model.int` and `data_model.char_signed`. `-dump-target` prints them, but they change nothing.
They are not part of this design until the compiler applies them. `profile` is not part of it
either: only its value `freestanding` has an effect, the same as the option `-freestanding`, and
`libc: none` is the way to say this in a manifest.

Rules:

- For an OS and architecture that the compiler knows, its own tables win. A manifest whose
  `data_model.pointer` or `endian` disagrees with them is an error.
- `-os` or `-arch` that disagrees with the manifest is an error, not an override.
- `-platform` overrides `platform_dir`. Other options, such as `-d`, add to the manifest.
- There are no target fields in `v.mod`. Its `backend` field selects one of the built-in backends,
  and `-b` overrides it.
- An unknown key is an error, so that a typo such as `linker_scrpt` is not silently lost. New keys
  need a new `schema` number. Master still ignores unknown keys.

## Platform module

The module is a directory of V files compiled as part of `builtin`. It **replaces** the whole bare
runtime of the OS (`vlib/builtin/linux_bare` and so on) and does not extend it. It needs a
freestanding build: `libc: none` in the manifest, `-freestanding`, or `-syscalls`. A hosted
manifest with a `platform_dir` is refused without one of these options.

These are the hooks that `builtin` uses:

| Hook | Purpose |
| --- | --- |
| `bare_print`, `bare_eprint` | Write to stdout and stderr |
| `bare_panic`, `bare_backtrace` | Report a panic and stop; return a backtrace |
| `__malloc`, `__malloc_align`, `__calloc`, `__free` | Allocation |
| `__exit` | Terminate; exported as `exit` |
| `malloc`, `realloc`, `free` | Allocation, called by their C names |
| `memcpy`, `memmove`, `memset`, `memcmp`, `strlen` | C memory functions |
| `getchar`, `vsprintf`, `vsnprintf`, `__qsort` | Rest of the C surface |

`__qsort` is exported as `qsort`. The signatures are in [doc/bare_metal.md] and
`vlib/builtin/linux_bare/libc_impl.v`. A program needs only the hooks that it reaches, and a C
library linked into the image can supply the C functions.

### Entry point

Without a platform module, the C backend generates `_start` for the freestanding targets that it
knows. This `_start` calls `v_bare_tls_init` and `v_bare_run_initializers` of the bare runtime,
and then `main`.

- `v_bare_custom_startup` turns off only the generation of `_start`. A platform module always sets
  it: the module owns the entry, and does the setup itself. On Cortex-M the entry is a vector
  table which points to `Reset_Handler`.
- `v_bare_no_startup` is broader. It also excludes the runtime parts that assume a C process:
  arguments, environment, TLS, initializers and thread startup.

`-freestanding`, `-syscalls` and `-bare` keep their meaning. `-bare-builtin-dir` is the older
spelling of `-platform`; the two cannot be combined.

## External backend

The C backend generates one C file, and the command replaces the C compiler step:

```
<command> --c <file> --cc <cc> --os <os> --arch <arch> --emit exe|object --out <path>
```

- `--cc` is the C compiler selected for this build.
- `--emit object` is used for `-is_o` and for an output that ends with `.o`.
- The command must exit with 0 and write one file to `--out`. The compiler checks that the file
  exists and is not empty, and then moves it to the output path. It does not check the format of
  the file.
- Any other result is a compilation error with the name and output of the command.
- The text after `ext:` is the path of one program. It is not a shell command and cannot contain
  arguments.

`examples/backend/ext_c_backend.v` is a reference implementation.

## In-process backend

The interface is in `vlib/v/backend/backend.v`:

```v ignore
pub interface Backend {
	api_version() int
	name() string
	supports(target pref.Target) bool
	generate(ctx &Context) !Artifact
}
```

An `Artifact` is a path and a kind: `object`, `executable`, `assembly` or `c_source`. The
read-only `Context` has `target`, `prefs`, `output_path`, `user_files` and `ast`: the checked and
transformed flat AST, the same tree that the C generator receives. It is not SSA.

The directory given to `-backend-source` holds a module named `backend`, which exports
`pub fn new_backend() v.backend.Backend`. Both options are needed: `-backend-source` names the
code and `-b` names the backend. The `v` command builds a compiler which contains the module,
caches it by the hash of the sources, and runs it. A backend with another `api_version()` than the
compiler is refused.

The interface exposes the AST and the preferences of the compiler, which change often. So it has
**no stability promise**: a backend belongs to one V version.

## Security

- A manifest is data. It cannot name a program to run: the command of an external backend comes
  only from `-b ext:` on the command line or in `VFLAGS`.
- `-target` is the opt-in for the `platform_dir` and the `preludes` of the manifest, which are
  code of the built program. Both stay inside the directory of the manifest.
- Manifest paths that are absolute, or that leave this directory with `..`, are always rejected.
  There is no option to allow them.
- Backend code runs with the rights of the user. Only `-b ext:` and `-backend-source` start it.
  There is no download and no sandbox.

# Remaining work

1. **Report missing hooks.** This is the main item. A missing hook is found only by the C compiler
   or the linker today. With a platform module, the compiler should report each V hook (`bare_*`,
   `__*`) that the program reaches and the module does not define, with its name and signature. C
   functions stay with the linker, because a C library can supply them.
2. **Reject unknown manifest keys**, also inside `data_model`.
3. **Apply or remove the fields without effect**, and remove `profile`. `libc: custom` is one of
   them: it selects no runtime. `data_model` must also accept `pointer` alone; today `long` and
   `int` are required beside it.
4. **Forward native inputs to external backends.** The command does not receive the C sources,
   objects and flags that the program or `vlib` adds with `#flag`. A plain hello world works, but
   a program with string interpolation does not link with the reference backend, because the
   garbage collector and the segfault handler of `builtin` are such inputs.
5. **Correct the documentation.** [doc/backends.md] announces a `v-ir 1` format and
   [doc/bare_metal.md] a `-noalloc` option and a `provides` list. None of them exist, and this
   design does not include them.

# Drawbacks

- Three contracts have to be kept working, and problems on private targets are hard to reproduce.
  `-dump-target` and the report of missing hooks are the tools for this.
- A manifest describes sizes, not calling conventions or struct layout. Unusual ABIs depend on the
  C compiler of the target.

# Rationale and alternatives

- **More targets in the compiler**: right for popular platforms, not for private and rare ones.
- **Only C as the interface**: enough for a new platform with a C compiler, and the recommended
  first step. It cannot serve a backend that needs the types and structure of the V program.
  In-process backends cover that.
- **Dynamic library plugins**: they need a stable ABI between the compiler and the plugin.

# Prior art

- **Rust** has the same three parts: target specifications in JSON, `#![no_std]` with a
  `#[panic_handler]`, and `-Z codegen-backend`. The first and the last are unstable there too,
  because they expose compiler internals.
- **TinyGo** describes its boards and chips with JSON files, which name the linker script and
  extra source files.
- **Go** needs changes in its toolchain and runtime for each new port, as V did.

# Unresolved questions

- When do the manifest, the platform hooks and the external protocol become stable? Items 1 to 4
  above have to be done first.
- Which of the fields without effect are applied, and which are removed?
- How does a manifest select a C toolchain and sysroot? [#32356] owns toolchains; today the user
  passes `-cc`, `-cflags` and `-ldflags`.
- Which boards are tested in CI? The Cortex-M examples run in QEMU, but need an ARM toolchain and
  `qemu-system-arm`.

# Future possibilities

- If a real backend needs it, pass the existing SSA text format (`vir 1`, `vlib/v/ssa/ir_spec.md`)
  through the external protocol.

[#36407]: https://github.com/vlang/v/pull/36407
[#36411]: https://github.com/vlang/v/pull/36411
[#36378]: https://github.com/vlang/v/pull/36378
[#36366]: https://github.com/vlang/v/pull/36366
[#32356]: https://github.com/vlang/v/issues/32356
[doc/targets.md]: https://github.com/vlang/v/blob/master/doc/targets.md
[doc/bare_metal.md]: https://github.com/vlang/v/blob/master/doc/bare_metal.md
[doc/backends.md]: https://github.com/vlang/v/blob/master/doc/backends.md
[doc/inprocess_backends.md]: https://github.com/vlang/v/blob/master/doc/inprocess_backends.md
