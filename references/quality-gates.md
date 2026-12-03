# Quality gates

Apply only the rows the change touches. Use the repository's own commands. A gate is
"not applicable" only with a concrete reason; a missing tool or service is an unrun check.

| Surface | Requirements | Evidence |
| --- | --- | --- |
| Architecture | Preserve dependency direction; one owner per invariant and state transition; explicit, cohesive interfaces; no speculative abstraction. | Trace entry points and callers; check the final diff for duplicated policy or dead wiring. |
| APIs and inputs | Validate type, size, range, encoding, ownership; preserve error semantics and compatibility; keep public contracts (schemas, interfaces, event and persisted formats, command behavior) stable and version incompatible changes explicitly; bound pagination and uploads. | Malformed, oversized, empty, and boundary inputs; consumer compatibility; unauthorized and cross-tenant access. |
| Domain logic and representation | Specify preconditions, postconditions, units, rounding, overflow and time semantics where they affect results. | Check a normal case against an independent oracle and exercise the boundaries that change the answer. |
| State and persistence | Atomicity, constraints, uniqueness, and concurrency control; exact representations where required. | Duplicate requests, lost updates, partial failure, recovery, realistic migration data. |
| Concurrency | Clear ownership of shared state; atomic check-then-act; cancellation and deadlines propagate; ordering assumptions stated; operations idempotent where retried or redelivered; locks released before network, disk, inference, subprocess, or callback work; immutable values, message passing, and ownership transfer over shared mutable state. | Races, duplicate and out-of-order delivery, retry exhaustion, cancellation mid-operation, shutdown, deadlock. |
| Resources | Pair acquisition with release; bound memory, files, sockets, tasks, queues, and pools. | Cleanup on error and cancel, repeated runs, leak checks. |
| Security and privacy | Least privilege; secure defaults; authorize each sensitive operation in one central place regardless of entry interface; stronger validation on delete, overwrite, publish, and charge than on reads; safe parsing and encoding; no embedded secrets; minimal sensitive data in logs. | Negative access tests; injection, path traversal, SSRF where relevant; log redaction. |
| UI and accessibility | Semantic controls, keyboard and focus, labels, responsive layout; loading, empty, error, success states; no duplicate destructive submits. | Component or browser tests, keyboard checks, supported viewports, accessibility tooling. |
| Performance | Find the bottleneck before optimizing; algorithmic and architectural wins before micro-optimizations; optimize behind existing interfaces, with every fast path keeping a correct generic fallback; keep correctness checks alongside speed. | Before/after on a representative workload with warmup, repetitions, variance, and comparable hardware and versions. |
| Build and supply chain | Honor pinned versions, lockfiles, generated sources, licenses; minimal dependencies and permissions. | Clean build, lockfile consistency, dependency review. |
| Operations | Typed configuration loaded and validated once at startup, with business logic receiving values rather than reading the environment; actionable config errors; defined rollout and rollback; structured logs and metrics designed with the feature that report decisions without determining them; no secrets or unbounded cardinality in telemetry. | Health checks, structured errors, metrics or traces, rollback steps. |

## Failure handling and resilient design

Trace a consequential operation from entry point through each effect to its caller. For each reachable failure, record **cause → effect state (not applied / applied / unknown) → recovery owner → caller-visible result**. Include handlers inherited from frameworks, SDKs and workers. A pure function may need only one error return.

| Decision | Action and deciding check |
| --- | --- |
| Reject or propagate | Use stable domain errors for invalid input, missing data, denied access or conflicts; keep underlying causes for diagnosis. Return expected absence only when the contract allows it. At the owning boundary, map to the right status, exit code or job disposition; expose no stack or sensitive input. Report unexpected faults once with safe correlation context; never turn a failed write into success. |
| Retry or stop | Retry a transient cause only if the effect is known not applied or the operation is safe to replay. Stop on invalid input, denied access, invariant failure or cancellation. For a version conflict, re-read and revalidate intent before a fresh attempt. A lost acknowledgement after commit calls for a status lookup or durable deduplication, not a blind retry. If neither is available, surface the unknown outcome. |
| Bound attempts | Choose one retry owner across caller, SDK and queue. Set a total monotonic deadline, per-attempt timeout, maximum attempts **including the first**, and a shared retry budget under load. For delayed retries use capped exponential backoff with jitter; honor a valid `Retry-After` only if it fits the remaining deadline, otherwise defer or stop. Cancel waits and in-flight work where supported; cancellation does not undo a committed effect. |
| Choose the replay unit | Follow the dependency's contract. After a serialization abort, retry the whole transaction from a fresh read, not the last statement; keep external effects outside the retryable body. For a partial batch, retry only unsettled items with known replay semantics. Resume a stream from a verified checkpoint rather than append a duplicate prefix. |
| Recover partial work | Use a transaction for local all-or-nothing effects. Across boundaries, persist progress and resume, reconcile, or compensate explicitly. For deduplication, reuse a stable operation key scoped to its owner, reject a changed payload under the same key, and retain the result across the replay window. Couple the key to the effect atomically or enforce it at the downstream effect owner. A local “seen” flag alone leaves a crash window. If compensation itself fails, keep a durable pending repair with an owner; don't claim rollback succeeded. |
| Contain overload | Bound queues and concurrency; apply backpressure or reject excess work before exhausting the dependency. Isolate failing dependencies or use a circuit breaker with a bounded recovery probe when simpler limits aren't enough. Use a fallback only if its quality, freshness and safety meet the contract; label degraded results. Terminal jobs need a recorded disposition and safe redrive policy. |
| Release and observe | Release resources and stop owned work on errors, partial acquisition, shutdown and cancel. Preserve the primary cause if cleanup also fails. Distinguish logical operations from attempts in telemetry: count retries, exhaustion, unknown outcomes and recovery without per-request metric labels. |

**Verification:** inject faults at the boundaries that change the decision: before send, after commit but before acknowledgement, and during recovery. Use a controlled clock, jitter source and fake dependency. Assert the result the caller receives, durable effect count, attempts and elapsed budget, and cleanup. Include permanent failure (one attempt), exhaustion, cancellation during backoff (no next attempt), concurrent redelivery and recovery after restart where applicable. If the operation must survive outages, also hold the dependency down under bounded load, restore it, and check that queued work drains without a retry storm. For example, a worker restarted after a charge succeeded but before its acknowledgement should finish the job with **one charge**, not merely return the same response twice.

## Stretch goals: run only the requested workflow

For a number, pin the metric and denominator before editing. For “all” or “every,” pin the revision, sources and search scope. Missing evidence stays visible; a useful smaller result does not meet the original target.

### Make it 100× faster

1. Define the measured operation (e.g., p95 end-to-end latency at fixed concurrency), representative inputs, output-equivalence rule and resource limits. Capture a repeatable baseline before profiling.
2. Profile the critical path. For a serial improvement, reconstruct the whole time: `unchanged = old total − old stage`; `estimated new total = unchanged + new stage`. Sanity-check the estimate: even eliminating that stage cannot beat `old total / unchanged` when unchanged time is positive. For overlapping stages, measure the critical path instead of adding durations. If the ceiling misses the target, change the algorithm, round trips or amount of work.
3. Compare paired baseline/candidate runs on identical data, hardware, versions, load and cache conditions; separate warm and cold if both matter. Record repetitions, spread and raw measurements. Verify results, tail behavior, error rate and resource use at the same load. Report **baseline time / new time** (or **new throughput / baseline throughput**); a 100× microbenchmark is not a 100× product speedup. If the target is out of reach, report the measured gain and limiting cost.

### Remove half the code without changing behavior

1. Pin the file set and counting command (e.g., first-party production source lines). Count the same categories on both revisions, including replacement code. Report exclusions such as generated/vendor files and tests separately; moving code, minifying it or dropping checks isn't a reduction.
2. Inventory observable contracts and consumers, including CLI/API, configuration, plugins/reflection, persisted formats, errors and side effects. Use call sites, build/registration metadata, supported variants and runtime evidence. No static references alone does not establish dead code; keep candidates with unknown consumers.
3. Characterize those contracts on the baseline. Remove unreachable paths or consolidate duplicate implementations in reversible slices. Differentially compare old and new on the same fixtures, then run relevant consumer, integration and release checks. Record **(before − after) / before** and any unverified surface. Stop short of 50% rather than sacrifice a contract.

### Turn historical bugs into property tests

1. Build a deduplicated ledger of fixes from reachable history, linked issues, incident records and existing regressions within scope. Record each fix ID, triggering case, intended rule and evidence. Don't rely solely on commit subjects containing “fix.” Name unavailable sources.
2. Generalize each failure into a falsifiable law. Choose an oracle independent of the implementation, generate inputs or action sequences around the triggering condition, and ensure the generator actually exercises it. Example: generate delivery orders with repeated job IDs; compare durable effects with the set of distinct accepted IDs, not just the final response. One law can cover several fixes; map each ID to its witness.
3. Replay the original case on pre-fix and fixed code when available. Shrink a generated failure and retain its seed, minimal example or trace. Confirm the property fails for the intended reason on the old behavior and passes on the fix; label a targeted mutant as a substitute, not historical proof. Keep a deterministic regression when no meaningful property fits. Report mapped / inventoried fixes, exceptions and unverified rows; an example alone is not property coverage.

### Discover implicit invariants; prove or refute them

1. Map scoped entry points, state, writers and transitions. Look for assumptions in types, guards, schema constraints, consumers, cleanup, ordering and past failures. For each candidate write a quantified predicate, its domain, preconditions and the source that depends on it. Distinguish desired guarantees from observed conventions.
2. Check the initial state and preservation by **every modeled transition**, including failure, retry, restart and interleavings. Use a checkable derivation, proof assistant, solver or exhaustive finite-state exploration as appropriate. Record assumptions (including arithmetic and scheduling), model-to-code correspondence, and the proof or replay command. Progress claims also need a termination argument or explicit fairness assumptions.
3. Give each row a verdict: **proved under stated assumptions**, **refuted** (smallest reachable counterexample and replay), **bounded only** (state/depth bounds), or **open** (missing obligation). Try to replay a model counterexample in the implementation before calling it a product bug. Tests and unsuccessful searches are not unbounded proofs; “all” is defensible only for the enumerated scope, not for undiscovered properties.

## Migration and rollback

Before a state or public-contract change, identify readers and writers, mixed-version
operation, data volume, locks, and the point where reversal becomes unsafe. Test old data
and interrupted or repeated runs. A code revert does not undo deleted data or external side
effects; document backup/restore or a forward repair. Never run production migrations,
credential changes, or deployments without explicit authorization.

## Legacy and polyglot code

Characterize existing behavior before changing it. Map each affected package to its own
toolchain; a green root command may not cover every package.

## Review questions

For Substantial work and above, answer each against the final diff:

1. What responsibility changed, where does it live, and does another part of the code
   already know the same rule?
2. Does the change stay local, with dependencies pointing inward and no external
   representation leaking into core logic?
3. Which additions are policy and which are mechanism, and are they kept apart?
4. What new invariant exists, and what invalid states are now possible?
5. What happens on failure, timeout, cancellation, and duplicate execution?
6. Who owns cleanup, what can grow without a bound, and what happens under concurrency?
7. Is each interface smaller and more stable than its implementation, and does each
   abstraction remove knowledge from callers?
8. Does this make the next related change easier, and can obsolete code now be deleted?
9. Do tests protect behavior rather than implementation details?
10. Is the complexity justified by a real requirement, and would another engineer know
    where to modify this behavior six months from now?
11. If work was delegated, does the report name each slice's scope, revision, evidence,
    read/not-read coverage, status, and which claims remain unverified, and does an
    in-scope gap block `COMPLETE`?
