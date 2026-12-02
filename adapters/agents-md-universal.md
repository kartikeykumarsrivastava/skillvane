# Adapter — AGENTS.md-based tools (Codex, Gemini CLI, Aider, Jules, others)

`AGENTS.md` is a widely adopted convention for repository-level agent instructions.

1. Copy `generated/AGENTS.md` to the repository root.
2. For Gemini CLI, also copy (or symlink) it as `GEMINI.md`, or configure the tool to read `AGENTS.md`.
3. Where a tool supports Agent Skills folders (e.g. `.agents/skills/`), copy the skills there as well.
4. Keep `skillvane/` and `PROJECT.lens.md` in the repo.
