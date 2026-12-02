# Adapter — Cursor & Windsurf

## Cursor
1. Copy `generated/cursor-skillvane.mdc` → `.cursor/rules/skillvane.mdc` (always-applied Navigator).
2. Keep `skillvane/` and `PROJECT.lens.md` in the repo; the rule tells the agent to load skills by path.
3. Optional per-stack rules, e.g. `.cursor/rules/java.mdc`:
   ```markdown
   ---
   description: Java/Spring conventions
   globs: ["**/*.java"]
   alwaysApply: false
   ---
   Follow @skillvane/skills/stacks/java-spring-boot/SKILL.md and @PROJECT.lens.md.
   ```
4. If your Cursor version supports Agent Skills folders, also copy skills to the supported skills path.

## Windsurf
Place the content of `generated/AGENTS.md` in a workspace rule under `.windsurf/rules/skillvane.md`
(activation: always on) and keep `skillvane/` in the repository.
