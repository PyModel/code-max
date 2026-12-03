<p align="center">
  <img src="banner.svg" alt="code-max: evidence, or it didn't happen" width="100%">
</p>

# code-max

An agent skill for implementing, debugging, reviewing, refactoring, and migrating code
where correctness matters. It asks for the smallest complete solution, proof that matches
the risk, and an honest `COMPLETE` / `PARTIAL` / `BLOCKED` report.

## How it works

- **Every coding task starts with `grill-with-docs`.** The agent checks the request against
  project docs, code and tests before editing. It looks up facts itself and asks you only
  about decisions that change the outcome. On hosts where only a user can invoke the named
  skill, it uses `grilling` and `domain-modeling`; if unavailable, `code-max` runs the grill
  inline. No extra installation is required. A resumed task reuses its agreed criteria.
- **Three modes.** Focused, Substantial, and High-risk. The mode sets how much process
  applies, so a small fix doesn't get migration-level ceremony. High-risk triggers (auth,
  payments, migrations, concurrency, public APIs, and others) are listed explicitly.
- **One loop.** Inspect, pin the contract and invariant, get a baseline, change the smallest
  coherent slice, then verify. A failure is sorted as an implementation defect, a bad
  assumption, an environment problem, or an ambiguous contract, and the agent loops back
  to the matching step. The agent finishes the requested goal, not just the interview, plan
  or first passing slice. It checks each agreed result, continues any safe, authorized work,
  and identifies the exact unblock for anything it cannot finish. A review stays a review.
- **Delegation, with one writer.** Fan out only for independent, read-only slices; brief each
  worker with an objective, scope, output contract, budget, and timeout; treat returns as
  evidence, not verdicts; report failed or unrun slices as gaps; review independently and
  keep synthesis in the parent.
- **Evidence scaled to risk.** Pre-fix evidence, recorded commands, and independent review
  scale with the mode. A skipped or unavailable check never counts as a pass.
- **Design rules.** Seven rule groups for the code the agent writes (ownership, boundaries,
  effects, failure, dependencies, change surface, tests) with a priority order for when
  they conflict, and review questions to answer against non-trivial diffs.
- **Failure and recovery.** Trace what failed, whether the effect happened, who can recover,
  and what the caller sees. For example, a payment timeout after commit is an unknown outcome:
  reconcile it or replay with downstream deduplication; a transient error alone doesn't make
  a second charge safe. Test the lost acknowledgement, cancellation and retry exhaustion.
- **References on demand.** Pick [quality gates](references/quality-gates.md) before the
  change, from domain logic and input validation through deployment and recovery. Use the
  [report template](references/report-template.md) to distinguish met targets from gaps.

## Install

Copy or symlink this directory into your agent's skills folder as `code-max`, for example:

```bash
git clone https://github.com/PyModel/code-max.git
ln -s "$PWD/code-max" ~/.claude/skills/code-max
```

Other hosts use their own skills paths: `~/.agents/skills`, `~/.cursor/skills`,
`~/.gemini/skills`, `~/.pi/agent/skills`, or `~/.config/opencode/skills`.

## Use

```text
Use code-max to fix the token refresh race. Preserve existing APIs.
Use code-max for a read-only review of the payment retry path.
```

For larger goals, ask for the outcome directly. Only the requested workflow applies:

| Ask | Evidence to expect |
| --- | --- |
| Make this operation 100× faster | Paired measurements on the same workload, equivalent results, actual speedup and remaining bottleneck. |
| Delete half the codebase without breaking behavior | Before/after counts under one counting rule, consumer and behavior comparisons, and anything unsafe to remove. |
| Turn every historical bug into a property test | A fix-to-property ledger, generated cases, reproducible failures, and explicit exceptions or missing history. |
| Find implicit invariants and prove them or find counterexamples | Scoped predicates, assumptions and replayable evidence; proofs, counterexamples, bounded searches and open obligations reported separately. |

These are targets, not promised results. A routine fix still follows the short loop;
trivial cosmetic edits skip the skill.

## Limits

Instructions can't force an agent to comply or sandbox what it runs, so you still need host
permissions, code review, and CI. The skill grants no authority to push, deploy, or override
project rules.

## License

[MIT](LICENSE)
