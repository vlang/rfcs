- Topic Name: `finite-model-checking`
- Start Date: 2026-12-23
- RFC PR: [vlang/rfcs#50](https://github.com/vlang/rfcs/pull/50)
- V Issue: [vlang/v#35817](https://github.com/vlang/v/issues/35817)

# Summary

Add `vlib/x/verify`, a pure-V finite model checker for safety properties.

A model describes a finite state machine: an initial state, the actions
enabled in a state, the state after an action, and the invariants every state
must satisfy. `verify.explore()` walks every reachable state breadth-first and
returns a `Proof`: either the whole reachable space was checked, a limit was
hit, or an invariant failed with the shortest action sequence that reaches it.

The API never calls a partial exploration a proof. This is the one Blood
lesson that matters most: a sample is not a proof, and a bounded run is not
exhaustive.

# Motivation

V has tests and assertions, but nothing that reasons about all reachable
states of a small model. Protocol bugs (a lock that can be held twice, an
airlock that can open both doors, a queue that can lose an item) hide in
interleavings that a hand-written test rarely hits. Exhaustive exploration of
an abstracted model finds them, and a shortest witness makes the bug
explainable.

The pieces are already in V: generic structs and functions, maps with string
keys, sum types, `datatypes.Queue`-style storage. No compiler change is
needed.

It also composes with `vlib/quick`: the same action sequence type can be used
for random simulation first and exhaustive checking second, and a failing
random walk can be shrunk with the tape from the `quick` shrinking RFC.

# Guide-level explanation

## A model

An airlock has an inner and an outer door. They must never be open together.

```v
import x.verify

struct Airlock {
mut:
	inner bool
	outer bool
}

enum Act {
	open_inner
	open_outer
	close_inner
	close_outer
}

fn init() Airlock {
	return Airlock{}
}

fn actions(s Airlock) []Act {
	return [.open_inner, .open_outer, .close_inner, .close_outer]
}

fn step(s Airlock, a Act) ?Airlock {
	mut n := s
	match a {
		.open_inner { n.inner = true }
		.open_outer { n.outer = true }
		.close_inner { n.inner = false }
		.close_outer { n.outer = false }
	}
	return n
}

fn key(s Airlock) string {
	return '${s.inner},${s.outer}'
}

fn check(s Airlock) []string {
	if s.inner && s.outer {
		return ['both doors open']
	}
	return []
}
```

## Exploring it

```v
proof := verify.explore(verify.Model[Airlock, Act]{
	init:    init
	actions: actions
	step:    step
	key:     key
	check:   check
}, verify.Options{ max_states: 1_000 })
println(proof)
```

For the model above the report is:

```text
violated: both doors open
trace: open_inner, open_outer
states: 4, edges: 12, depth: 2
```

If `open_inner` is refused while the outer door is open (and vice versa), the
same code reports:

```text
proved: all 4 reachable states checked
```

## Reading a proof

```v
proof.assert_proved() // panics unless the verdict is proved
```

`Proof.verdict` is one of:

- `.proved`: every reachable state was checked.
- `.bounded`: a `max_states` or `max_depth` limit was hit; the result is
  evidence, not a proof.
- `.violated`: an invariant failed; `trace` is the shortest action sequence.

# Reference-level explanation

## API

```v
module verify

pub struct Model[S, A] {
pub:
	init    fn () S
	actions fn (s S) []A
	step    fn (s S, a A) ?S
	key     fn (s S) string
	check   fn (s S) []string
}

@[params]
pub struct Options {
pub:
	max_states int  = 10_000
	max_depth  int  = 100
	deadlock   bool = true
}

pub enum Verdict {
	proved
	bounded
	violated
}

pub struct Stats {
pub:
	states int
	edges  int
	depth  int
}

pub struct Proof[A] {
pub:
	verdict Verdict
	stats   Stats
	trace   []A
	detail  string
}

pub fn explore[S, A](model Model[S, A], options Options) Proof[A]
pub fn (p Proof[A]) assert_proved()
```

If V's generic function fields in a generic struct prove awkward, the
fallback is a callback form with the same semantics:

```v
pub fn explore[S, A](init S, actions fn (S) []A, step fn (S, A) ?S,
	key fn (S) string, check fn (S) []string, options Options) Proof[A]
```

## Exploration

1. Check `init()`, then enqueue it.
2. Pop a state breadth-first.
3. For each action in `actions(s)`:
   - `step(s, a)` returning `none` means the action is disabled; no edge.
   - otherwise deduplicate the successor by `key(succ)`.
   - if new: check invariants, record parent and action, enqueue.
4. If a check returns a non-empty list, stop and reconstruct the shortest
   trace by walking parent links backwards.
5. If the queue empties, the verdict is `proved`.
6. If the number of discovered states exceeds `max_states`, or the depth
   exceeds `max_depth`, the verdict is `bounded` with the stats so far.
7. If `deadlock` is true and a reachable state has no enabled action, that is
   a violation with detail `deadlock`.

Storage uses `[]S` for states, `map[string]int` for keys, a `[]int` queue with
a head index (no `remove(0)`), and parallel parent/action arrays. No threads,
no globals, no hidden runtime.

## Contract

- `key` must return the same string for behaviorally equivalent states and
  different strings for states that must be distinguished. The checker cannot
  detect key collisions; a collision silently merges states. Document this in
  the function's doc comment, as `map` keys already require user care.
- `actions` and `check` must not mutate the state. V's default immutability
  enforces this unless the user takes a mutable copy.
- `step` must be deterministic and pure. A step that depends on time or I/O
  makes the proof meaningless.
- `S` and `A` should be value-like. A model with owning payloads must clone
  deliberately; the checker stores states for the duration of the run.
- The trace is the shortest action sequence only with respect to BFS and the
  order of actions returned by `actions`.

## Verdict discipline

`proved` requires an exhausted queue. Any limit produces `bounded`. A
violation is always `violated`, even when it is found after a limit would
have applied. This mirrors Blood's `Proof.Proved` / `Bounded` / `Sampled`
split and prevents the common "it passed 10,000 states, so it's correct"
mistake.

## Performance

The map key is a string; models should choose compact keys. For a first
version, state-space sizes of 10^5 to 10^6 are expected to be practical.
The checker is single-threaded; parallelism is a later possibility.

# Drawbacks

- State-space explosion limits it to small abstract models.
- A string key per state costs memory and hashing time.
- The API adds a generic vlib module to maintain.
- Users may mistake `bounded` for `proved` if they ignore the verdict; the
  API names and `assert_proved` are designed to prevent that, but cannot
  force it.
- Generic function fields may stress V generics; the callback fallback is
  less pleasant.

# Rationale and alternatives

- **External model checkers** (TLA+, Alloy, Spin, Apalache): more powerful,
  but not V, not integrated, and they require a separate specification
  language. Useful for complex protocols, not for a V test suite.
- **Random simulation only** (quick + shrinking): finds bugs but never proves
  exhaustiveness. Good as a front end, not as the whole answer.
- **A vpm module first**: lower risk, but no stdlib integration and no shared
  vocabulary. The plan can start in `vlib/x/verify` (experimental namespace)
  and move if it stabilizes.
- **Do nothing**: V keeps only example-based tests for state machines.

# Prior art

- **Blood `pkg/verify`** (`Model<S, A>`, `Proof<A>`, `explore`, `liveness`,
  `linearizable`): the direct inspiration and the source of the verdict
  discipline.
- **TLA+ / TLC** and **PlusCal**: the standard for protocol modeling.
- **Alloy**: relational bounded model finding.
- **Spin/Promela**: explicit-state model checking.
- **Stateright** (Rust): model checking embedded in a systems language.
- **Hypothesis stateful testing** and **QuickCheck state machines**:
  property-based state machine testing.
- **Jepsen**: history-based linearizability checking in practice.

# Unresolved questions

1. `vlib/x/verify` or a vpm module first?
2. Generic `Model` struct with function fields, or the callback form?
3. State key: a user `key` function, or a `Hash` constraint on `S`?
4. Should `Proof` be a sum type (`Proved`, `Bounded`, `Violated`, `Unknown`)
   instead of an enum plus fields?
5. Deadlock default: on or off?
6. How should action sequences be rendered for humans (`A` needs a render
   function, or `A` must implement `str()`)?
7. Should `explore` reject a model whose `step` returns a state with a key
   already seen but different behavior? (It cannot detect this in general.)
8. Do we want a `ReachTracker`-style coverage API in v1?

# Future possibilities

- Liveness properties via SCC decomposition and fairness.
- Conformance checking and refinement against a real implementation.
- Linearizability checking for concurrent histories.
- Random simulation using `vlib/quick`, with the shrinking tape turning a
  failing walk into a small reproducible action sequence.
- Mutation gates: a deliberately broken model must produce `violated`.
- Mermaid/statechart rendering of the explored graph and of witnesses.
- Parallel exploration by partitioning the frontier.

# Implementation plan (draft)

1. `vlib/x/verify/verify.v`: `Model`, `Options`, `Verdict`, `Stats`, `Proof`.
2. `vlib/x/verify/explore.v`: BFS, dedup, witness reconstruction, limits.
3. `vlib/x/verify/verify_test.v`: airlock (safe and buggy), a counter model
   with a known shortest trace, bounded cases, deadlock, and a passing model.
4. `vlib/x/verify/README.md`: the airlock tutorial.
5. `examples/verify/airlock.v` if the module lands in vlib.

Tests must prove both directions: the buggy airlock is `violated` with the
shortest trace, and the fixed one is `proved`. A model that hits `max_states`
must be `bounded`, never `proved`.
## Liveness

The safety checker answers "can a bad state happen?". Liveness answers "does
something good eventually happen, on every fair run?".

### Properties

- `eventually P` (`<>P`): P holds at least once on every run. A finite run may
  end before P, so a reachable terminal state without P is a violation.
- `always_eventually P` (`[]<>P`): P holds infinitely often.
- `eventually_always P` (`<>[]P`): after some point, P always holds.
- `leads_to P ~> Q`: whenever P holds, Q holds later.

### Fairness

Without fairness a scheduler can starve an action forever, so almost every
useful model fails. Weak fairness: an action enabled continuously must
eventually be taken. Strong fairness: an action enabled infinitely often must
eventually be taken.

In an SCC-based checker both are checked on the candidate lasso cycle: weak
fairness requires every action enabled in *every* cycle state to be taken in
the cycle; strong fairness requires every action enabled in *any* cycle state
to be taken. This is the standard explicit-state approximation; it is not full
Büchi acceptance.

### API (names settled with the implementation)

```v
pub enum Fairness {
	none
	weak
	strong
}

pub struct LivenessProperty[S] {
pub:
	name  string
	kind  LivenessKind
	holds fn (s S) bool
	goal  fn (s S) bool // leads_to only
}

pub fn check_liveness[S, A](model Model[S, A], properties []LivenessProperty[S], options LivenessOptions) []LivenessProof[A]
```

### Algorithm

1. Explore the reachable graph once, reusing the safety explorer's BFS,
   deduplication and limits.
2. Tarjan SCC over the reachable graph.
3. For each property, classify accepting SCCs:
   - `[]<>P`: an SCC where P never holds and that contains a cycle.
   - `<>P`: a reachable terminal state without P, or an SCC where P never
     holds.
   - `<>[]P`: an SCC containing a state without P (a cycle can revisit it).
   - `P ~> Q`: a terminal state or SCC reachable from a P state, where Q never
     holds.
4. A candidate must be reachable and fair under the selected fairness.
5. Reconstruct a lasso: a BFS path to the SCC entry (stem) and a cycle inside
   the SCC that visits the offending state or action (cycle).

### Algorithm details

The four properties do not share one reachability rule:

- `<>P`: the whole run must avoid P. Search the `!P` subgraph from the initial
  state; a fair cycle there (or a terminal state) is a counterexample. If P is
  on the stem, the property is already satisfied.
- `[]<>P`: only the cycle must avoid P. Any reachable SCC with no P state is a
  candidate, even if the stem passed through P.
- `<>[]P`: the cycle must contain a `!P` state so that `!P` repeats forever.
- `P ~> Q`: after a P state the path must avoid Q. Take the `!Q` subgraph,
  compute its bad SCCs and terminal states, and check which are reachable from
  any P state by reverse reachability.

Fairness set for an accepting SCC `C`:

- weak: every action label with an edge from every state of `C` to somewhere
  must have an edge inside `C`;
- strong: every action label with an edge from some state of `C` must have an
  edge inside `C`.

Only actions with an internal edge count as satisfiable for v1: an action that
is enabled but can only leave `C` means the run cannot stay in `C` fairly, and
the approximation reports no fair cycle. This is documented, not hidden.

A fair lasso cycle is stitched: start at the offending state, and for each
required action take a path inside `C` to a state where it is enabled, take the
edge, and continue. `C` is strongly connected, so every hop exists. The cycle
may be longer than the shortest one; it is still a valid fair witness.

### Verdicts

`proved` only when no violation was found and exploration was exhaustive.
`bounded` when `max_states` or `max_depth` was hit. `violated` carries the
lasso and the property name. A bounded run is never reported as proved.

### Drawbacks

- SCC fairness is an approximation of full Büchi acceptance.
- Liveness needs the whole reachable graph, so it uses more memory than safety
  BFS.
- The reported cycle is one witness, not necessarily the shortest.

### Alternatives

- Full Büchi-automaton product for general LTL: much more general and much
  bigger.
- Random simulation with a step budget: finds bugs but never proves.
- External model checkers (TLA+/TLC, Spin).

### Prior art

- **Blood** `pkg/verify` liveness engine: Tarjan SCCs, Weak/Strong fairness,
  `Eventually`, `AlwaysEventually`, `EventuallyAlways`, `LeadsTo`.
- TLA+/TLC, Spin/Promela, Büchi automata.
- Stateright (Rust).

### Unresolved

- Property API: a struct with function fields versus separate generic
  functions per property.
- Lasso representation: actions, state ids, or both.
- Exact fairness semantics and how to test them.
- Sharing the exploration graph with `explore` instead of walking twice.
- Memory limits for large graphs.
