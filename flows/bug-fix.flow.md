---
name: bug-fix
description: Hypothesis-driven defect resolution — root cause, failing regression test, minimal fix, verification, review and commit. Use for bugs, exceptions, incidents and flaky tests.
skillvane:
  version: 1.0.0
  stages:
    - { id: diagnose, skill: debugger,      exit: "root cause confirmed with evidence" }
    - { id: reproduce,skill: test-writer,   exit: "test fails for the right reason" }
    - { id: fix,      skill: code-generator,exit: "minimal fix applied" }
    - { id: verify,   skill: test-writer,   exit: "regression + existing tests green" }
    - { id: review,   skill: code-reviewer, exit: "no blockers" }
    - { id: commit,   skill: commit-crafter,exit: "fix(...) commit ready" }
  checkpoints: [diagnose]
  gates: [definition-of-done, hallucination]
---

# 🔀 Flow: Bug Fix

**Red → Green → Prevent.**

1. **diagnose** — facts table, hypotheses, confirmed root cause. *Checkpoint: confirm RCA before fixing.*
2. **reproduce** — write a test that fails *because of the bug* (not because of setup).
3. **fix** — smallest change addressing the root cause, not the symptom.
4. **verify** — the new test passes; the full suite stays green.
5. **review** — focus on side effects and similar code paths with the same flaw ("where else?").
6. **readme** — only if the fix changes config, commands or documented behaviour (`readme-generator`); otherwise note "README unaffected".
7. **commit** — `fix(scope): …` with `Refs:` and the root cause in the body.

## Incident mode
If production is impacted, insert a **mitigate** step before `diagnose` (feature flag, rollback, config) and
label it clearly as mitigation, not fix.
