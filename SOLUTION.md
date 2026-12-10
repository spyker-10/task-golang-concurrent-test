# Solution

Only `measured_worker.go` and `main_test.go` were changed.

## Problem 1: the count does not always match

`m.value++` is not one step: it reads the value, adds one and writes it back.
When two goroutines do it at the same time they can read the same value, and
one increment is lost.

Fix: a `sync.Mutex` protects the counter.

- The lock is held only around `m.value++`, not around `m.Worker.Work()`,
  so the workers still run in parallel.
- `Value()` takes the same lock: a counter shared between goroutines must be
  read under the same protection it is written with.

## Problem 2: the test takes over 20 seconds

The test used `SlowWorker`, which sleeps 5 seconds at every call. The test is
about the counter, not about the work, so it now uses `FastWorker`, a worker
whose `Work()` returns at once. `worker.go` is unchanged.

## How it was checked

| | Before | After |
|---|---|---|
| `go test -race .` | `WARNING: DATA RACE` at `m.value++` | no report |
| `go test .` | over 20 seconds | about half a second |
