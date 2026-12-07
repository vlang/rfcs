- Topic Name: c-standard-selection
- Start Date: 2026-12-06
- RFC PR: [vlang/rfcs#40](https://github.com/vlang/rfcs/pull/40)
- V Issue: [vlang/v#33326](https://github.com/vlang/v/issues/33326)

# Summary

Replace the hard-coded `c99` boolean with two independent preferences:

- `Preferences.c_std`: the language standard (`c89`, `c90`, `c99`, `c11`,
  `c17`, `c23`, or the `gnuNN` equivalents).
- `Preferences.c_extensions`: `iso` or `gnu`, overriding the standard's
  implicit extension mode.

The user-facing flags are a single `-std` plus `-c-extensions`. `-c99` is
deprecated.

# Motivation

V previously hard-coded `gnu11` with a `c99` boolean. Adding a single `-std`
flag exposed a semantic lie: `-std=c89` made generated C look like C89 while
the runtime and third-party sources were quietly compiled as gnu11. That is
two decisions hidden behind one flag.

Users need to say two different things: "compile my code as strict ISO C" and
"allow GNU extensions because the V runtime needs them." A single flag cannot
express both, so the two axes must be independent.

# Guide-level explanation

`-std` accepts `c89`, `c90`, `c99`, `c11`, `c17`, `c23` and their GNU
equivalents `gnu89`, `gnu99`, `gnu11`, `gnu17`, `gnu23`. Both `-std VALUE` and
`-std=VALUE` work; unknown values fail with a diagnostic listing the valid
ones. With no flags, builds keep the historical gnu11 default.

`-c-extensions=iso|gnu` overrides the extension mode independently:

| Invocation | Generated C shape | Compiler standard |
|---|---|---|
| `-std=c89` | C89 | C89, strict; fails when a GNU construct cannot be lowered |
| `-std=c89 -c-extensions=gnu` | C89 | gnu11 for the unit and runtime |
| `-std=gnu89` | C89 | gnu89, GNU extensions allowed |
| no flags | default | gnu11 (unchanged) |

MSVC maps C23 to C17 and TinyCC maps C11 and later to C99. Every downgrade
prints a one-line warning with a documentation URL. `-error-c-std-downgrade`
turns those warnings into errors so CI can enforce the requested standard.

`-c99` still works but warns and maps to `-std=c99 -c-extensions=gnu`. New
code should use the explicit spelling.

# Reference-level explanation

## Validation and preferences

`Preferences.c_std` and `Preferences.c_extensions` are the single source of
truth. Validation happens during CLI parsing; both flags list their accepted
values on failure. `Preferences.c99` is removed.

The effective standard spelling is computed from the pair: ISO selections
produce `cNN`, GNU selections `gnuNN`. A separate runtime spelling uses
gnu11 for GNU-mode selections below C11, because V's `static inline` helpers
need C99 inline semantics to be pruned. This is an explicit opt-in, never a
silent conversion of a strict ISO selection.

## Generated C portability

Compatibility macros are emitted once, with bodies chosen by the preprocessor:

- `V_NULL` — `nullptr` in C23, `((void*)0)` otherwise.
- `V_ALIGNOF(x)` — `_Alignof(x)` in C11+, `__alignof__(x)` otherwise.
- `V_WEAK`, `V_NOINLINE`, `VNORETURN` — GNU spellings under `__GNUC__`, empty
  or ISO equivalents otherwise.

This keeps generated C as one source that compiles under every standard,
instead of specializing it from the `-std` string.

## Strict ISO lowering

For strict C89/C90 the driver:

1. hoists `for (type i = ...)` declarations out of loop headers;
2. reuses the existing MSVC compatibility pass to lower GNU statement
   expressions to ISO C;
3. converts generated line comments to block comments;
4. checks the result for remaining language-level GNU extensions and fails
   with a diagnostic naming the file, construct and the `-c-extensions=gnu`
   escape hatch.

Guarded compiler hints are not flagged: gcc defines `__GNUC__` even under
`-std=c89`, so they are valid there.

## Downgrades and cache keys

MSVC uses `/std:c11` or `/std:c17`, with C23 downgraded to C17. TinyCC
downgrades C11+ to C99. gcc/clang pass the standard through. The
`Preferences` pair participates in the type-checker cache key, and the object
link-plan key tracks the effective standard spelling, which encodes the
extension mode.

## Drawbacks

- Strict C89 currently builds with gcc/clang but `-pedantic-errors` cannot be
  clean: C90 has no 64-bit integer type, while V emits `i64`/`u64` as
  `long long`. The practical strict-C89 bar is therefore `-std=c89` without
  `-pedantic-errors`; a pedantic bar should target C99 or later.
- A strict ISO build can fail where a GNU-only runtime feature has no
  fallback; the diagnostic points at the construct and offers GNU mode.
- The GNU extension inventory is large; fallbacks land incrementally.

## Alternatives

- **Keep one flag and silently pick gnu11 for the runtime:** rejected; it is
  the semantic lie this RFC removes.
- **Choose macro bodies from the `-std` string at codegen time:** rejected;
  it duplicates the standard decision and makes generated C non-portable.
- **Drop strict ISO entirely:** rejected; users need a way to know when their
  code cannot be compiled strictly.

## Implemented follow-ups

- `$if c_std == 'c11'` is a public compile-time query for library authors
  (vlang/v#33343), folded at parse time from `Preferences`.
- `-strict-c` (vlang/v#33344) is a shortcut for `-c-extensions=iso` plus
  `-error-c-std-downgrade`, enforcing the selected standard across all C
  sources and refusing compiler downgrades.
- `-cxx-std` (vlang/v#33345) selects the C++ standard for helper objects,
  reusing the same validation, `Preferences` and cache-key machinery. The
  default remains `gnu++17`.

## Migration

No flags: unchanged. `-c99`: still works with a deprecation warning and the
`gnu99` mapping; `Preferences.c99` is removed. `-std=c89` now builds with
gcc/clang instead of silently using a gnu11 runtime.
