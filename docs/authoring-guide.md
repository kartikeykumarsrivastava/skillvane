# Authoring Guide — writing a great SkillVane skill

## The 7 tests of a good skill

| # | Test | Question to ask |
|---|---|---|
| 1 | **Trigger test** | Would the description alone make an agent pick this skill for the right requests — and not for the wrong ones? |
| 2 | **Stranger test** | Could a competent engineer new to the team follow the Procedure and produce the same result? |
| 3 | **Checkable test** | Can a reviewer verify every rule was followed? |
| 4 | **Boundary test** | Is "When not to use" as sharp as "When to use"? |
| 5 | **Budget test** | Is `SKILL.md` under ~500 lines, with depth pushed to `references/`? |
| 6 | **Portability test** | Is it free of tool-specific syntax (no Copilot/Claude/Cursor-only directives)? |
| 7 | **Eval test** | Are there at least 3 evals, including one "must not" case? |

## Workflow

1. Run `/vane forge <idea>` — the `skill-forge` skill interviews you and drafts the skill.
2. Or copy `templates/SKILL.template.md` into `skills/<group>/<name>/SKILL.md`.
3. Write the **description first**. It is the only part always in context, so it must carry the trigger.
4. Write the **Procedure** as numbered, imperative, verifiable steps.
5. Add **Do not** rules from real incidents ("we once logged a full PAN" → "Do not log card numbers").
6. Add evals in `evals/<name>.evals.md`.
7. Run `/vane lint skills/<group>/<name>`. Fix all errors.
8. Add a row to `REGISTRY.md` and an entry to `CHANGELOG.md`.
9. Raise a PR. Skills are code: review them like code.

## Description formula

> **<Verb>s <object> <qualifier>. Use when <situation 1>, <situation 2> or <situation 3>.**

✅ "Writes Flyway migrations that are backward-compatible and reversible. Use when changing a database schema, adding columns or renaming tables."
❌ "Database helper."

## Common anti-patterns

| Anti-pattern | Fix |
|---|---|
| Kitchen-sink skill covering design + code + tests | Split into focused skills; chain them in a flow |
| Vague rules ("write clean code") | Replace with checkable rules ("methods ≤ 30 lines; one level of abstraction") |
| Copy-pasted framework docs | Link or summarise; keep only team-specific decisions |
| Hard-coded versions in many skills | Put versions in the Lens; skills reference "the Lens version" |
| No "Do not" section | Add one — it is where incidents become prevention |
