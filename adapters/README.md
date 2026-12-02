# 🔌 Adapters — one source of truth, every AI tool

SkillVane content (skills, flows, gates, Lens) is tool-neutral. Adapters tell you **where to put it** so each
tool picks it up natively.

| Tool | Native skill support | Always-on instructions | Commands | Guide |
|---|---|---|---|---|
| Claude Code / Claude apps | ✅ Agent Skills (`.claude/skills/`) | `CLAUDE.md` | `.claude/commands/*.md` | [claude.md](claude.md) |
| GitHub Copilot (VS Code, CLI, cloud agent) | ✅ Agent Skills (`.github/skills/`, `.claude/skills/`, `.agents/skills/`) | `.github/copilot-instructions.md`, `AGENTS.md` | `.github/prompts/*.prompt.md`, custom agents `.github/agents/*.agent.md` | [copilot-vscode.md](copilot-vscode.md) |
| ChatGPT | ➖ via Project files / GPT knowledge | Project or Custom GPT instructions | Typed `/vane` commands | [chatgpt.md](chatgpt.md) |
| Cursor / Windsurf | ➖ via rules | `.cursor/rules/*.mdc`, `.windsurf/rules/` | Typed `/vane` | [cursor-windsurf.md](cursor-windsurf.md) |
| Codex, Gemini CLI, Aider, others | varies | `AGENTS.md` / `GEMINI.md` | Typed `/vane` | [agents-md-universal.md](agents-md-universal.md) |

> Tool features change quickly. If a path below does not work in your version, check that tool's current
> docs — the SkillVane content itself does not need to change.

## Ready-to-drop files — `generated/`
| File | Copy to |
|---|---|
| `generated/CLAUDE.md` | repo root `CLAUDE.md` |
| `generated/AGENTS.md` | repo root `AGENTS.md` |
| `generated/copilot-instructions.md` | `.github/copilot-instructions.md` |
| `generated/skillvane.agent.md` | `.github/agents/skillvane.agent.md` |
| `generated/vane-feature.prompt.md` | `.github/prompts/vane-feature.prompt.md` |
| `generated/cursor-skillvane.mdc` | `.cursor/rules/skillvane.mdc` |
| `generated/chatgpt-instructions.md` | ChatGPT Project instructions / Custom GPT "Instructions" |
