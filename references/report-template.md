# Report template

Use the project's own PR or issue format when it carries the same facts. Omit empty
sections. Never include secrets, personal data, or raw sensitive logs.

```text
Status: COMPLETE | PARTIAL | BLOCKED
Mode: Focused | Substantial | High-risk

Acceptance:
- Criterion -> PASS / UNMET / BLOCKED; evidence

Changes:
- File/symbol -> root cause, behavior, compatibility impact

Verification:
- Command or manual check -> observed result
- Mark FAIL, NOT RUN, WAIVED, NOT APPLICABLE distinctly from PASS

Target-specific evidence (include only the requested rows):
- Recovery: failure point -> effect state -> owner/action -> caller result; fault-injection check
- Speed: metric/workload -> baseline vs candidate, spread, ratio; equivalence and resource checks
- Removal: counting rule -> before/after and net %; preserved contracts tested, unknown consumers
- Historical bugs: sources/range -> fix IDs, property + oracle, witness/seed, red/green evidence;
  count property-covered fixes separately from example-only, unmapped and unverified fixes
- Invariants: scope/predicate -> assumptions -> proof, reachable counterexample, bound or open item;
  link derivation or replay and identify transitions or surfaces not covered

Findings:
- Severity; location; impact; fixed or next action

Operations (High-risk only):
- Migration; rollout; rollback; observability

Delegation (if used):
- Slice -> worker -> revision (clean/dirty) -> evidence path -> read/not read
  Status: DONE/FAILED/TIMED_OUT/UNRUN; claims: verified/unverified

Limits:
- Unknowns, unavailable checks or reviews, pre-existing failures, remaining work
```

A passing local suite, a pushed branch, a merged PR, and a deployed service are four
separate claims; each needs its own evidence.
