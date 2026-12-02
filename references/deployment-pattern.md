# Practical deployment pattern

A runaway guard should stop a task that is stuck or repeating itself while leaving
ordinary agent work available. Keep the first version small, then add persistence only
when the runtime needs it.

## The basic circuit breaker

Put admission checks immediately before the provider request, where the host can count
the real attempts. Keep one logical job identity across the user turn, tool calls,
SDK retries, and automatic continuations.

A practical baseline has three checks:

- **Call cap:** bounds physical provider attempts, including retries.
- **Elapsed-time cap:** refuses new calls after a job's deadline.
- **No-progress cap:** stops when the same user input and latest tool observations
  repeat without meaningful change.

Make a limit hit terminal for that job. The guard should not return an error that an
SDK interprets as retryable, reset the job identity, swap models, or silently dispatch
the same work through another path. Report the stop once, retain useful progress, and
let unrelated jobs continue.

These limits bound runaway behavior; they do not measure task quality or promise a
specific bill. Keep provider spending limits or subscription reserve checks separate
from the per-job circuit breaker.

## When a durable ledger is needed

An in-memory job object is enough only while one process owns the complete execution.
Use a shared, durable ledger when work can move through a queue, run on multiple
workers, restart mid-task, or be delivered more than once.

The host adapter should use a stable execution key and atomically:

- reject duplicate dispatch while the same task has an active worker;
- preserve counters and stop state across retries and restarts;
- count attempts across child calls and continuation turns;
- retain checkpoints so a stopped task can be diagnosed or resumed deliberately.

A conversation ID alone may not identify one scheduled execution. Give each new
scheduled execution fresh accounting, while retries or duplicate deliveries of that
same execution keep its original identity. Never treat a replay as a fresh job just
because it reached a different worker.

## Preserve useful agent behavior

Keep the guard narrow. A runaway in one task should not disable normal chat, tools,
memory, unrelated tasks, scheduled work, or background reviews. Count model calls made
by scheduled work and reviews under their own job identities, and stop review-on-review
loops rather than turning off every review.

A separate operator hold or emergency stop can be useful for maintenance, but it is
an optional fleet control. It should not be confused with the per-task circuit breaker.

## Hermes notes

The Hermes guide describes where to attach the guard and what to verify. Hermes
internals vary by version. Confirm the actual model dispatch path and every process
that can create model clients; a plugin hook in one process does not automatically
cover a dashboard, worker, or web backend.

Do not copy a production deployment's private paths, credentials, or infrastructure
settings into a portable skill. Recreate the same boundary and identity guarantees
using the paths and persistence mechanisms supported by your own host.

## Experience and validation

In our own adapted agent workload, the circuit breaker has not needed to stop a task
so far; ordinary tasks continue to run well and token use has stayed low. This is
encouraging operational experience, not a guarantee for other models, workloads, or
runtime integrations.

Test limits without live model spend first. Verify normal work still passes, the
configured call and time boundaries, repeated no-progress detection, stop behavior
outside retry loops, duplicate dispatch, and counter persistence if using a durable
ledger. Then confirm the deployed service account and every model-hosting process use
the hook. See [testing](testing.md) for the repository test commands and limits.
