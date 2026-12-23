- Topic Name: `quick-shrinking`
- Start Date: 2026-12-23
- RFC PR: [vlang/rfcs#TBD](https://github.com/vlang/rfcs/pull/TBD)
- V Issue: [vlang/v#35805](https://github.com/vlang/v/issues/35805)

# Summary

Add deterministic replay and shrinking to `vlib/quick`.

A failing property currently reports the first random value that broke it. It can
be enormous and it cannot be reproduced exactly without also remembering the seed
and the number of cases run before it. This RFC makes `quick` record the random
choices a case consumed, shrink that choice sequence while the property still
fails, and report a minimal counterexample together with a replay token.

The `Generator[T]` interface does not change. Existing generators, tests and the
`check()` signature keep working.

# Motivation

`vlib/quick` landed in `dev` as V's equivalent of Go's `testing/quick`
([PR #32057](https://github.com/vlang/v/pull/32057)). Its README says
"Shrinking counterexamples is future work". This RFC is that work.

Random counterexamples are hard to debug. For a string property the first
failure may be 57 random characters; the actual bug may need a 4-character
input. Shrinking turns the first failure into the smallest one the shrinker can
find, which is usually the difference between a useless report and a regression
test.

Deterministic replay matters for CI and for bug reports. A seed alone is not
enough: `check()` runs cases in order, so the failing value depends on the seed
*and* the case index *and* the V version. A token that encodes the exact choice
sequence is a stable artifact that can be pasted into an issue, kept in a
regression test, or replayed after a refactor.

The same tape/replay core is the foundation for the next Blood-inspired step,
finite model checking: an explored action sequence is also a replayable choice
sequence. Doing the tape now keeps that option open without committing V to a
verification framework.

V's philosophy is small, explicit, no hidden magic. This proposal adds an
opt-in API to an existing vlib module, changes no syntax, and keeps the simple
`check()` entry point simple.

# Guide-level explanation

## Shrinking

`quick.check()` keeps its signature:

```v
import quick

fn reverse_str(s string) string {
	r := s.runes()
	mut out := []rune{len: r.len}
	for i, c in r {
		out[r.len - 1 - i] = c
	}
	return out.string()
}

fn test_reverse_is_involution() {
	mut g := quick.StringGenerator{ max_len: 64 }
	cases := quick.check(mut g, fn (s string) bool {
		return reverse_str(reverse_str(s)) == s
	})!
	assert cases == 100
}
```

When a property fails, `check()` still returns an error, but the message now
names the shrunken counterexample and its replay token:

```text
quick: counterexample after 3 cases: "aaaa" (shrunk from 57 draws; replay: qk1.…)
```

Code that wants the value itself uses `check_report()`:

```v
fn test_strings_are_short() {
	mut g := quick.StringGenerator{ max_len: 64 }
	report := quick.check_report(mut g, fn (s string) bool {
		return s.len < 4
	}, quick.Config{ seed: 7 })
	f := report.failure or { panic('expected a counterexample') }
	assert f.value.len == 4 // the shortest failing length, not 57
	println('minimal counterexample: ${f.value}')
	println('replay with: ${f.token()}')
}
```

The mental model is: **a counterexample is a shortest sequence of random choices
that still fails**. The generator is replayed from those choices; it is never
asked to inspect or edit a value directly.

## Replay

`Failure.token()` returns a self-contained token. `quick.replay()` runs it
again:

```v
fn test_replay_example() {
	mut g := quick.StringGenerator{ max_len: 64 }
	token := 'qk1.…' // from a previous Failure
	v := quick.replay(mut g, fn (s string) bool {
		return s.len < 4
	}, token)!
	assert v.len == 4
}
```

If the property no longer fails (the bug was fixed, or the generator changed),
`replay()` returns an error instead of silently passing. A token is not a
regression test by itself: keep the property and the expected value, and use the
token to debug.

## Configuration

Shrinking is on by default and can be turned off:

```v
quick.Config{
	seed: 7
	max_count: 100
	shrink: false
	max_shrinks: 1_000
}
```

# Reference-level explanation

## Rng tape

`Rng` gains private tape state. No public field is added:

```v
pub struct Rng {
mut:
	state u64
	tape  []u64 // recorded or replayed raw draws
	pos   int
	mode  RngMode // normal | record | replay
	draws []Draw  // metadata of the last replay, for the shrinker
}

struct Draw {
	value  u64
	lo     u64
	hi     u64
	ranged bool
}
```

`next_u64()` always advances the xorshift state, then:

1. computes the next value from `state` as today;
2. in replay mode, if `pos < tape.len`, returns `tape[pos]` instead;
3. increments `pos`;
4. in record mode, appends the returned value to `tape`;
5. records a `Draw` (raw, or with the range when called from `next_int_range`).

`next_int_range(lo, hi)` keeps its current contract and records `lo`/`hi` as
metadata. Because it is implemented through `next_u64()`, replaying the raw draw
reproduces the same integer.

`new_rng(seed)` is unchanged. The replay constructors are module-internal
(`new_rng_replay(seed_state u64, tape []u64)`); users never build an `Rng` by
hand.

## Recording one case

Before case `i`, `check_report()` calls `rng.start_case()`, which clears the tape
(keeping capacity), resets `pos`, saves `state0 := rng.state`, and switches to
record mode. After the case:

- on success, the tape is discarded;
- on failure, it captures
  `Failure{ value, rendered, original, state: state0, tape: rng.tape.clone(), cases: i, shrinks: 0 }`.

Clearing per case is what makes the tape a property of one failure instead of
the whole run.

## Shrinking

The shrinker works on the tape as a `ShortLex` sequence:

1. shorter tapes are smaller;
2. at the first differing index, a smaller `u64` is smaller.

A candidate is accepted only if replaying it still makes the property fail.
Accepted candidates restart the search from the smaller tape.

Candidate order per round:

1. **Chunk deletion**: for chunk sizes `n/2, n/4, …, 1`, delete each contiguous
   chunk. This is `ddmin`-style and removes whole generated elements.
2. **Range-aware value minimization** for each index, using the metadata from
   the last replay:
   - ranged draw `[lo, hi)`: `lo`, `lo + 1`, midpoint, `value / 2` clamped to
     `[lo, hi)`, `value - 1`;
   - raw draw: `0`, `1`, `value / 2`, `value - 1`.
3. Repeat until no candidate is accepted or the replay budget runs out.

Sketch:

```v
fn shrink[T](mut gen Generator[T], prop fn (v T) bool, cfg Config, start Failure[T]) Failure[T] {
	mut best := start
	mut budget := cfg.max_shrinks
	for budget > 0 {
		mut improved := false
		for cand in candidates(best.tape, best.draws) {
			if budget == 0 {
				break
			}
			budget--
			res := replay_case(mut gen, prop, best.state, cand)
			if res.failed && shortlex_less(cand, best.tape) {
				best = res.failure
				best.shrinks = start.shrinks + (cfg.max_shrinks - budget)
				improved = true
				break
			}
		}
		if !improved {
			break
		}
	}
	return best
}
```

The shrinker is heuristic. It is not a proof of global minimality; it is a
bounded greedy search. That is the same contract as QuickCheck, Hypothesis and
Blood's ShortLex shrinker.

## Public API

```v
pub struct Failure[T] {
pub:
	value    T      // the shrunken counterexample
	rendered string // gen.render(value)
	original string // gen.render(first failing value)
	tape     []u64
	state    u64
	cases    int // 0-based case index of the first failure
	shrinks  int // candidate replays spent shrinking
}

pub fn (f &Failure[T]) token() string

pub struct Report[T] {
pub:
	passed  int
	failure ?Failure[T]
}

@[params]
pub struct Config {
pub:
	max_count   int  = 100
	seed        u64  = 1
	shrink      bool = true
	max_shrinks int  = 1_000
}

pub fn check[T](mut gen Generator[T], prop fn (v T) bool, cfg Config) !int // unchanged signature
pub fn check_report[T](mut gen Generator[T], prop fn (v T) bool, cfg Config) Report[T]
pub fn replay[T](mut gen Generator[T], prop fn (v T) bool, token string) !T
```

`check()` delegates to `check_report()` and formats the error from
`Failure`:

```text
quick: counterexample after 3 cases: "aaaa" (shrunk from 57 draws; replay: qk1.…)
```

Its success value (`max_count`) is unchanged.

## Replay token

Versioned, textual, checksummed:

```text
qk1.<state-hex>.<count>.<v0-hex>-<v1-hex>-….<fnv1a64-hex>
```

- `qk1` is the format version.
- `state` is the `Rng.state` at the start of the failing case (not the original
  seed; the state already includes earlier cases).
- `count` is the tape length, so truncation is detected.
- The checksum covers everything before it.

Malformed tokens, wrong versions, wrong counts and checksum mismatches are
errors. A token that replays successfully is an error (`quick: replay no
longer fails; the property or generator changed`). Tokens are tied to the exact
generator and property; the format cannot detect that they were swapped, only
that replay drifted.

Hex is chosen for v1 because it is debuggable and dependency-free. A shorter
base64 form can be added later behind the same version prefix.

## Guarantees

- **Determinism**: same V version, generator, property and seed produce the
  same tape and the same shrunken value.
- **No false accept**: a candidate replaces the current failure only if the
  property fails on it.
- **Bounded work**: at most `max_shrinks` replays.
- **No API break**: `Generator`, `Rng` construction, and `check()` signatures
  are unchanged; only the failure message improves.
- **All backends**: the implementation is pure V (no threads, no C).

## Interaction with other V features

- **Generics/interfaces**: unchanged; `check_report()` is generic exactly like
  `check()`.
- **Ownership**: `Failure[T]` owns one `T`. The property receives `T` by value
  as today; each replay generates a fresh value. No new lifetimes.
- **Overflow**: tape arithmetic uses wrapping where intended, consistent with
  `Rng`'s existing `@[ignore_overflow]`; `-check-overflow` must keep the same
  seeded results.
- **`v test`**: not coupled. Properties are ordinary test functions; seed/fuzz
  flags for the test runner are a separate future RFC.
- **Panics**: a property that panics is not shrunk in v1; the panic aborts as it
  does today. `recover()`-based shrinking is a future possibility.

# Drawbacks

- The raw-choice tape is not type-aware. Shrinking quality depends on how
  generators map draws to values; range metadata mitigates but does not remove
  this.
- Shrinking can be slow for expensive properties. The budget bounds it, but a
  default of 1,000 replays may be too high for slow tests; callers can lower it.
- Replay tokens are long for draw-heavy properties (roughly 18 characters per
  draw in hex).
- The public surface of `quick` grows (`Failure`, `Report`, `replay`, two
  `Config` fields), and generic API in vlib is a maintenance commitment.
- Tokens are not self-validating against generator/property changes; drift is
  detected only when replay passes.

# Rationale and alternatives

**Tape-based integrated shrinking (chosen).** It needs no change to
`Generator`, works for every existing and future generator, and matches how
Blood's `std.Tape` and Hypothesis work. The generator does not need a shrink
method, and composite generators shrink automatically because their draws are
on the same tape.

**Generator-level shrinking** (`shrink(v T) []T` on `Generator`): semantically
better minimal examples, but it breaks the interface, every generator author
must implement it, and composite generators must reimplement shrinking. It can
be added later as an optional custom hook.

**Seed search**: rerun nearby seeds and keep the smallest failing value. Cheap,
but has no structural notion of "smaller" and is much worse in practice.

**Byte tape** instead of `u64`: fewer bits, but loses the range information and
forces many rejected candidates. A `u64` per draw matches `Rng` exactly.

**Free-monad / rose-tree shrinking** (Hedgehog): better minimality, much bigger
API and conceptual cost. Not worth it for V's first shrinking implementation.

**Do nothing**: counterexamples stay large and unreproducible without external
bookkeeping. The `quick` README already calls shrinking future work.

# Prior art

- **QuickCheck** (Claessen & Hughes, 2000): type-directed generators plus
  `shrink`. The standard starting point.
- **Hypothesis** (Python): integrated shrinking over a choice sequence, which
  is the same architectural idea as this RFC.
- **Hedgehog** (Haskell): integrated shrinking with rose trees.
- **proptest / quickcheck** (Rust): strategy-level shrinking.
- **Elm fuzz**: fuzzer-driven shrinking.
- **Go `testing/quick`**: V's `quick` is modeled on it; Go has generators but
  no shrinking, which is exactly the gap this RFC fills.
- **Blood** (`std.Tape`, `ShortLex` shrinker, `bt1_` replay tokens): a
  contemporary systems-language design with the same tape/replay/shrink
  architecture, and the direct inspiration for this proposal.

# Unresolved questions

1. Should `check()` shrink by default, or should shrinking live only in
   `check_report()`? This RFC recommends shrinking in both, since it only runs
   on failure.
2. Naming: `check_report` vs `check_detailed` vs `check_shrinking`.
3. Token format stability: is the textual hex form part of the API, or an
   implementation detail with only "opaque string" guaranteed?
4. Default `max_shrinks`: 1,000? 10,000? Should it scale with tape length?
5. Should `Failure` store `T` or only its rendered form? Storing `T` is more
   useful but adds a generic payload to the report.
6. How should a property that panics interact with shrinking (`recover()`)?
7. Should generators be able to provide a custom shrinker or a `size` hint?
8. Should the tape be exposed as `[]u64` or an opaque `Tape` type?
9. Do maintainers want this in `quick`, or in a new `vlib/x/quick`-style module?

# Future possibilities

- `v test --seed`, `--fuzz`, `--replay` flags, using the same tape.
- Finite model checking (`x/verify`): explore a state space and shrink an
  action sequence with this tape.
- Mutation testing: assert that a deliberately broken implementation is caught.
- Compile-time generator derivation for structs and enums.
- Corpus persistence and parallel property runs.
- Panic shrinking via `recover()`.
- Custom shrink hints on `Generator`.
