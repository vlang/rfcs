- Topic Name: Deterministic concurrency testing (virtual clock + replayable scheduler)
- Start Date: 2026-12-24
- RFC PR: [vlang/rfcs#TBD](https://github.com/vlang/rfcs/pull/TBD)
- V Issue: [vlang/v#35932](https://github.com/vlang/v/issues/35932)

# Summary

Add an opt-in, library-only module `vlib/x/det` for deterministic concurrency
tests: a virtual clock, cooperative tasks driven step-by-step, seeded replay,
and bounded breadth-first exploration of interleavings. No compiler, runtime,
or language changes.

# Motivation

Concurrency tests using real `spawn`, channels, and `time.sleep` are flaky,
slow, and hard to reproduce. A test that fails once on CI often cannot be
replayed. V has explicit concurrency building blocks (`spawn`, `sync`,
`x.async`) and `x.scheduler` provides deterministic timestamps via
`run_pending(now_unix)`, but nothing controls task *interleaving order* in a
test or searches for a failing schedule.

Blood offers `Tasks.Deterministic` and `SimClock`. `x.det` provides the same
testing value with a much smaller, library-only design consistent with V's
small-language bet and with `x.async`'s documented position of adding no
scheduler.

# Guide-level explanation

A test owns a `Model[T]` containing shared state `T` and a `Scheduler[T]`.
Each task is a pure step function that performs one atomic action and returns
`step_yield()`, `step_sleep(d)`, or `step_finish()`:

```v
import time
import x.det

struct Account {
	mut:
		balance int
}

fn main() {
	mut m := det.new_model(Account{}, det.Config{seed: 7})
	m.go('deposit', fn (mut ctx det.Context[Account]) det.Step {
		ctx.shared.balance += 10
		return det.step_finish()
	})
	m.go('timer', fn (mut ctx det.Context[Account]) det.Step {
		if ctx.task_steps == 0 {
			return det.step_sleep(50 * time.millisecond)
		}
		assert ctx.now == 50 * time.millisecond
		return det.step_finish()
	})
	m.check_with(fn (mut ctx det.Context[Account]) bool {
		return ctx.shared.balance >= 0
	})
	res := m.run()
	assert res.status == .completed, res.message
	assert res.final_time == 50 * time.millisecond
}
```

`run()` picks among ready tasks using a seeded xorshift64* stream. When no task
is ready, the clock jumps to the earliest pending wake-up. `RunResult.names`
reports the exact task order; `RunResult.message` describes a deadlock,
invariant failure, or step limit.

To search for a failing interleaving instead of testing one seeded order,
provide a factory that builds a fresh model:

```v
import x.det

struct State {
	mut:
		value int
}

fn make_model() det.Model[State] {
	mut m := det.new_model(State{}, det.Config{max_steps: 20})
	m.go('inc', fn (mut ctx det.Context[State]) det.Step {
		ctx.shared.value++
		return det.step_finish()
	})
	m.go('dec', fn (mut ctx det.Context[State]) det.Step {
		ctx.shared.value--
		return det.step_finish()
	})
	m.check_with(fn (mut ctx det.Context[State]) bool {
		return ctx.shared.value >= 0
	})
	return m
}

fn main() {
	res := det.explore(make_model, det.ExploreConfig{
		max_steps: 20
		max_schedules: 100
	})
	assert res.status == .invariant_failed
	println('failing schedule: ${res.names}')
	_, bad := det.replay(make_model, res.trace, det.Config{max_steps: 20})
	assert bad.shared.value < 0
}
```

`ExploreResult.trace` is a list of ready-list choice indices and can be passed
directly to `det.replay` to reproduce the same failing run.

# Reference-level explanation

- **Module**: `vlib/x/det`; explicitly a test/verification aid, not a
  production concurrency runtime.
- **Clock**: a `time.Duration` owned by the scheduler, starting at `Config.start`.
  `step_sleep(d)` parks a task until `now + d` (negative durations are clamped
  to zero). When no task is ready, the clock jumps to the minimum pending
  wake-up and wakes all tasks due by then.
- **Ready order**: registration-order stable ready list. Seeded runs choose an
  index via xorshift64*; `replay` and `explore` use explicit choice indices into
  the same ready list.
- **Invariant**: `check_with` installs a `fn (mut Context[T]) bool` evaluated
  after every step. A `false` result stops with `.invariant_failed` and reports
  the step, task name, and virtual time.
- **Terminal states**: `.completed`, `.deadlock` (tasks remain but none can
  wake), `.invariant_failed`, `.step_limit`, `.schedule_limit`.
- **Exploration**: breadth-first over bounded choice prefixes, returning the
  shortest failing trace. Because task state lives in closures, each candidate
  is reconstructed by replaying from the `make` factory rather than by cloning.
- **Determinism scope**: guaranteed only for tasks that use `ctx.shared` for
  shared state, suspend only through `step_yield` / `step_sleep`, and avoid
  `spawn`, real time, blocking I/O, unsafe code, and foreign calls inside step
  functions. The library does not intercept arbitrary memory writes. V's
  `@[nosuspend]` contract can enforce this restriction in code that opts into
  it.

# Drawbacks

- A second, test-only concurrency model alongside `spawn` and `x.async`.
- Tasks must be written in cooperative step form, with explicit suspension
  points; a long computation within one step is indivisible.
- State-space growth is exponential; `max_steps` and `max_schedules` bound it.
- Only interleaving bugs in explicitly modeled shared state are found, not raw
  data races on non-atomic memory.

# Rationale and alternatives

- **Record/replay real threads**: preserves production code, but complex,
  platform-dependent, and hard to explore exhaustively.
- **DPOR / compiler model checker**: more powerful, but a large compiler and
  runtime project contrary to opt-in, small-surface goals.
- **Extend `x.scheduler.run_pending` with fake timestamps**: already possible for
  sequential time-driven jobs, but cannot interleave concurrent tasks or search
  schedules.
- **Do nothing**: concurrency tests remain flaky and timing-dependent.

# Prior art

- **Blood**: `Tasks.Deterministic`, `SimClock`.
- **Rust `loom`** and **`shuttle`**: permutation/schedule exploration for
  concurrent data structures and async code.
- **D**: deterministic scheduling in unit tests.
- **Erlang/Elixir**: controlled message-interleaving tests.

# Unresolved questions

1. Should deterministic channel and mutex primitives be added as scheduler
   steps?
2. Should exploration gain partial-order reduction or user-provided state
   signatures to prune equivalent states?
3. Should `@[nosuspend]` be used to enforce the determinism contract on step
   functions?
4. How should failing traces be written to test output for CI reproduction?

# Future possibilities

- Deterministic channels, locks, and timers whose operations are scheduler
  steps.
- Optional partial-order reduction and state hashing for larger models.
- Integration with `vlib/quick` shrinking for failing schedules.
- Compiler-assisted enforcement of the determinism contract via `@[nosuspend]`.
