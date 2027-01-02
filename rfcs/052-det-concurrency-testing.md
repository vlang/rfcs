- Topic Name: Deterministic concurrency testing (virtual clock + replayable scheduler)
- Start Date: 2026-12-24
- RFC PR: [vlang/rfcs#52](https://github.com/vlang/rfcs/pull/52)
- V Issue: [vlang/v#35932](https://github.com/vlang/v/issues/35932)

# Summary

Add an opt-in, library-only module `vlib/x/det` for deterministic concurrency tests: a virtual
clock, cooperative tasks driven step by step, seeded replay, and bounded breadth-first exploration
of interleavings. No compiler, runtime, or language changes.

# Motivation

Concurrent algorithms fail in rare interleavings. A test with real `spawn`, channels and
`time.sleep` runs only the interleavings the OS happens to pick, and a failure seen once on CI
often cannot be replayed. `x.det` tests a small *model* of the algorithm instead, where the test
controls the order of steps and the time. It does not run or fix existing `spawn` tests.

V already has neighbouring tools:

- `v -race` finds data races in real code, in the schedules that actually run. It does not choose
  the schedule, and does not report a wrong order of properly synchronized operations.
- `x.verify` explores every reachable state of a state machine that the user writes as `init`,
  `actions`, `step` and `key` functions.
- `x.scheduler` takes deterministic timestamps via `run_pending(now_unix)`, but runs its jobs
  sequentially.

What is missing is a way to write the model as *tasks* that yield, sleep and wait, with virtual
time, and to replay one schedule of it. `x.det` adds that as a library, consistent with V's
small-language bet and with `x.async`'s documented position of adding no scheduler.

# Guide-level explanation

A test owns a `Model[T]` with shared state `T` and a list of tasks. Each task is a step function.
One call performs one atomic action on `ctx.shared` and returns what the task does next:
`step_yield()`, `step_sleep(d)`, `step_wait(mut ctx, cond)` or `step_finish()`:

```v ignore
import time
import x.det

struct Account {
mut:
	balance int
}

fn main() {
	mut m := det.new_model(Account{}, det.Config{ seed: 7 })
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

`run()` picks among the ready tasks with a seeded random stream. When no task is ready, the clock
jumps to the earliest pending wake-up, so the test does not really sleep.

To search for a failing interleaving instead of testing one seeded order, pass a function that
builds a fresh model. This one finds a deadlock between two tasks that take two locks in opposite
order:

```v ignore
import x.det

struct Locks {
mut:
	held [2]bool
}

fn locker(first int, second int) fn (mut det.Context[Locks]) det.Step {
	return fn [first, second] (mut ctx det.Context[Locks]) det.Step {
		match ctx.task_steps {
			0 {
				return det.step_wait(mut ctx, fn [first] (s &Locks) bool {
					return !s.held[first]
				})
			}
			1 {
				ctx.shared.held[first] = true
				return det.step_wait(mut ctx, fn [second] (s &Locks) bool {
					return !s.held[second]
				})
			}
			else {
				// `second` is free here: take it, do the work, release both.
				ctx.shared.held[first] = false
				return det.step_finish()
			}
		}
	}
}

fn make_model() det.Model[Locks] {
	mut m := det.new_model(Locks{}, det.Config{})
	m.go('ab', locker(0, 1))
	m.go('ba', locker(1, 0))
	return m
}

fn main() {
	res := det.explore(make_model, det.ExploreConfig{})
	assert res.status == .deadlock
	assert res.names == ['ab', 'ab', 'ba', 'ba']
	again, _ := det.replay(make_model, res.trace, det.Config{})
	assert again.status == .deadlock
}
```

With `locker(0, 1)` for both tasks, `explore` returns `.completed`.

# Reference-level explanation

## API

```v ignore
pub enum Status {
	completed
	deadlock
	invariant_failed
	step_limit
	schedule_limit
	invalid_trace
}

pub struct Config {
pub:
	seed      i64 = 1 // 0 means 1
	start     time.Duration
	max_steps int = 10000
}

pub struct ExploreConfig {
pub:
	max_steps      int  = 100
	max_schedules  int  = 2000
	check_deadlock bool = true
}

pub struct Context[T] {
pub mut:
	shared &T
pub:
	now        time.Duration
	task_id    int // registration index; -1 when the initial state is checked
	task_name  string
	steps      int // steps taken by all tasks so far
	task_steps int // steps taken by this task so far
}

pub struct RunResult {
pub:
	status     Status
	final_time time.Duration
	steps      int
	trace      []int    // choice indices, for `replay`
	names      []string // task names, for display
	message    string
}

pub struct ExploreResult {
pub:
	status    Status
	steps     int // length of the failing trace, or of the last prefix checked
	schedules int // number of prefixes checked
	trace     []int
	names     []string
	message   string
}

pub fn step_yield() Step
pub fn step_sleep(d time.Duration) Step
pub fn step_wait[T](mut ctx Context[T], cond fn (state &T) bool) Step
pub fn step_finish() Step

pub fn new_model[T](state T, cfg Config) Model[T]
pub fn (mut m Model[T]) go(name string, step_fn fn (mut Context[T]) Step) int
pub fn (mut m Model[T]) check_with(invariant fn (mut Context[T]) bool)
pub fn (mut m Model[T]) run() RunResult
pub fn replay[T](make fn () Model[T], choices []int, cfg Config) (RunResult, Model[T])
pub fn explore[T](make fn () Model[T], cfg ExploreConfig) ExploreResult
```

`Step` is opaque. `Model[T]` has one public field, `shared`, for checking the final state.

## Scheduling

- **Ready list**: the unfinished tasks that can run now, in registration order. It is rebuilt
  after every step and every clock jump. A task that yielded is ready. A sleeping task is ready
  once its wake-up time is reached; a duration of zero or less is a yield.
- **Waiting**: a task that returned `step_wait` is ready exactly while `cond` holds. Conditions
  are evaluated in registration order whenever the ready list is rebuilt, so a task that runs
  after a wait can rely on its condition: no other task runs in between. Conditions must be pure;
  `cond` gets an immutable reference, so the compiler rejects direct writes to the state.
- **Clock**: starts at `Config.start` and moves only when no task is ready, to the earliest
  pending wake-up. A timeout therefore never fires while another task can still run; a task that
  polls with `step_yield` stops the clock, and should use `step_wait` or `step_sleep`.
- **Deadlock**: unfinished tasks, none ready, and no pending wake-up.
- **Invariant**: `check_with` installs a function that is evaluated on the initial state, as
  `x.verify` does, and after every step. It must not change the state. `false` stops with
  `.invariant_failed`; `message` has the step, the task name and the virtual time.
- **Trace**: always a list of choices, one per step, each an index into the ready list at that
  step. `run`, `replay` and `explore` all return it in this form and `replay` accepts it. It is
  not a list of task ids; use `names` for display.

## Run and replay

`run` chooses each step with an xorshift64* stream from `Config.seed`. `replay` builds a model
with `make`, takes `seed` and `max_steps` from its `cfg`, follows `choices`, and then continues
with the order from `cfg.seed` until the run ends. It also returns the model. Both stop with:

- `.completed`: all tasks finished;
- `.invariant_failed` or `.deadlock`;
- `.step_limit`: `max_steps` steps were taken and unfinished tasks remain. This is never
  `.completed`. A failure reached by then wins over the limit;
- `.invalid_trace` (`replay` only): a choice is outside the ready list, or choices are left after
  all tasks finished. Usually the model has changed since the trace was recorded.

## Exploration

`explore` checks choice prefixes breadth-first, starting with the empty one, and in index order
within one length. Each prefix is run on a fresh model from `make`. Only the steps of the prefix
itself are judged, never a generated suffix. The first failure is returned, so its trace is a
shortest one: no failing schedule has fewer steps.

`max_schedules` bounds the number of prefixes checked, including the empty one. `max_steps` bounds
their length. Without a failure, the status says what was covered:

- `.completed`: every schedule of the model was followed to its end. No schedule was cut by a
  limit. This is a statement about the model, not about the real code.
- `.step_limit`: every prefix of up to `max_steps` steps was checked, but at least one schedule
  was cut there with unfinished tasks.
- `.schedule_limit`: prefixes within `max_steps` remain unchecked. It wins if both limits were
  hit, because coverage is then incomplete even up to `max_steps`.

With `check_deadlock: false` a deadlocked schedule counts as ended, for models in which some tasks
wait forever by design.

## Determinism

`replay` and `explore` reconstruct the model for each schedule; they do not copy it. So `make`
must create all mutable state afresh. A captured reference to heap data that outlives one model
carries changes into the next one, and the trace then no longer reproduces the failure.

Step functions must keep shared state in `ctx.shared` and must not use `spawn`, real time,
unseeded randomness, blocking I/O or global variables. The library does not check this.
`@[nosuspend]` on a named step function helps only in part: it rejects operations that may
suspend, but not globals, `unsafe` writes or other nondeterminism. It is also conservative: it
rejects array append, map access and most string operations, and it cannot be put on anonymous
functions.

## Draft implementation

[vlang/v#35967](https://github.com/vlang/v/pull/35967) predates this text. It has no `step_wait`,
so it cannot report a deadlock. It returns task ids in `RunResult.trace`, reports an invalid
choice as `.step_limit`, and does not check the initial state. It has to be changed in these
points to match the RFC. It also contains `Queue` and `shrink`, which are not part of this
proposal.

# Drawbacks

- A second, test-only concurrency model, and a second explorer next to `x.verify`.
- The model is written by hand. It can differ from the real code, and a bug in the real code that
  the model does not have is not found.
- Tasks need explicit suspension points; one step is indivisible.
- The number of schedules grows exponentially; `max_steps` and `max_schedules` bound it.

# Rationale and alternatives

- **Use `x.verify`**: it also searches breadth-first, with invariants, deadlock detection and
  shortest traces. It also merges equal states, which lets it prove models with cycles, and checks
  liveness. `x.det` does neither, and proves nothing beyond its bounds. Two independent tasks of
  ten steps have 121 states, but 705,431 prefixes for `explore` to check.
  - Use `x.verify` when the algorithm is easy to write as states and actions, when a proof is
    wanted, or when the state space is too large without merging.
  - Use `x.det` when the algorithm is easier to write as tasks with sleeps and waits. No `key`
    function is needed, and `run` covers long seeded schedules that exhaustive search cannot
    reach.
- **Make `x.det` a front end over `verify.explore`**: `x.verify` stores and keys each state, but a
  task may keep state in its closure, which the library can neither copy nor compare. The state
  would have to be the choice prefix. That finds the same traces, but every key is then unique, so
  merging gains nothing. See Unresolved question 3.
- **Record/replay real threads**: preserves production code, but complex, platform-dependent, and
  hard to explore exhaustively.
- **Do nothing**: `x.verify` remains the way to test a concurrent algorithm, with program counters
  and time modelled by hand.

# Prior art

- **Blood**: `Tasks.Deterministic`, `SimClock`.
- **Rust [`loom`](https://github.com/tokio-rs/loom)** and
  **[`shuttle`](https://github.com/awslabs/shuttle)**: run the real code many times under a
  controlled scheduler, after its `std` primitives are replaced with their own. `loom` explores
  the executions, `shuttle` picks them at random. `x.det` runs hand-written models instead.
- **Go [`testing/synctest`](https://pkg.go.dev/testing/synctest)**: runs real goroutines with a
  fake clock that advances when all of them are blocked, and panics on deadlock. It has the same
  clock rule, but does not explore schedules.
- **Erlang [Concuerror](https://github.com/parapluu/Concuerror)**: a stateless model checker that
  systematically tests the process interleavings of Erlang programs.

# Unresolved questions

1. Should helpers for channels and mutexes be added on top of `step_wait`?
2. Should exploration gain partial-order reduction or user-provided state signatures to prune
   equivalent states?
3. Should `x.det` and `x.verify` share one breadth-first core? This is preferable if it stays
   simple and does not replay each prefix several times.
4. How should failing traces be written to test output for CI reproduction?

# Future possibilities

- Deterministic channels and locks built on `step_wait`, and a FIFO `Queue` for message-passing
  models, as in the draft.
- Shrinking of failing seeded runs, as in the draft. `explore` does not need it, since its traces
  are already shortest.
