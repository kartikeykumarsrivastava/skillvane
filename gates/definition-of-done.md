---
name: definition-of-done
description: Baseline completeness gate for any code-producing answer.
---

# 🚦 Gate: Definition of Done

| # | Check | Evidence required for ✅ |
|---|---|---|
| D1 | Code is complete — no placeholders presented as done | Scan for `TODO`, `...`, `implement later`, empty catch blocks |
| D2 | Compiles in principle — imports, types, symbols resolve | Walk-through of each new symbol; or actual build output at T2+ |
| D3 | Tests exist for new/changed behaviour | Coverage map from `test-writer` |
| D4 | Tests pass | Actual run at T2+; at T0/T1 mark ⚠️ "not executed" |
| D5 | Lens conventions followed | Naming, layering, banned list checked |
| D6 | No unrelated changes | Diff limited to the change plan |
| D7 | Docs updated where behaviour/config/API changed | README/API doc/changelog diff or "n/a" |
| D8 | Backward compatibility considered | Contract/schema changes noted with migration |
| D9 | **Standard README present and current** — new project/module has a `README.md` from `readme-generator`; changes that affect features, commands, config, dependencies, APIs or structure include a README diff | README report with no ❌ sections; or "n/a — internal change, README unaffected" with reason |

**Result:** ✅ all pass · ⚠️ any check passed only with caveat (e.g. not executed) · ❌ any check failed.
