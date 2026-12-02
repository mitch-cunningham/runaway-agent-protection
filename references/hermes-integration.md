# Hermes integration

Hermes is one integration target; the portable skill and reference helper do not
depend on Hermes. Its internal APIs and process layout can change between versions,
so inspect the installed version before wiring a guard.

## Start with the actual call path

1. Identify every process that can create model clients: gateway, worker, dashboard,
   web or desktop backend, and any separate scheduler.
2. Find the real provider or proxy endpoint and the model-request dispatch boundary.
   Do not assume that one plugin covers every process or transport.
3. Load one canonical guard module before clients are created. Install the HTTPX
   hook only for actual inference hosts, or use a native hook when Hermes uses another
   transport.
4. Create one logical job at the outer task/turn boundary. Carry it through model
   calls, tool results, retries, and automatic continuations.
5. Treat a guard stop as final outside SDK and gateway retry handling. Show the stop
   once, preserve progress, and keep unrelated tasks running.

For a single-process setup, the in-memory helper in `scripts/guard.py` demonstrates
the call-boundary checks. Use an explicitly configured host list and a stable Job
object; a job ID string by itself does not restore counters.

## Multi-agent and queued work

If Hermes delegates work across workers, restarts processes, or can redeliver jobs,
use a durable shared ledger keyed by a stable task or execution identity. Reserve
attempts atomically before dispatch, preserve the stop state across restarts, and
reject duplicate dispatch of an active execution. Give a new scheduled execution a
fresh identity; retries of that execution keep the same one.

Keep usage-based subscription controls separate from the circuit breaker. They can
provide an additional reserve or maintenance hold when the platform exposes reliable
usage information, but they are not required for the basic per-job guard.

## Verify the real deployment

Test with mocks before using live model calls. Check the supported transport, exact
call boundary, stop propagation, SDK retries, scheduled tasks, duplicate delivery,
and durable state if applicable. Restart all model-hosting processes and verify using
their service account. Confirm that normal tools, memory, reviews, and unrelated
scheduled jobs still work.

The adapter in this repository is not a complete drop-in Hermes plugin. Do not copy
private production paths or credentials into a shared repository. See the
[practical deployment pattern](deployment-pattern.md) for the reusable architecture
and [testing guide](testing.md) for offline checks.
