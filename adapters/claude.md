# Adapter — Claude (Claude Code, Claude desktop/web)

Claude understands the Agent Skills format natively, so SkillVane skills load with progressive disclosure out of
the box.

## Claude Code (repository)
```text
your-repo/
├── CLAUDE.md                      ← copy adapters/generated/CLAUDE.md
├── PROJECT.lens.md                ← your Lens
├── skillvane/                     ← this pack (AGENT.md, REGISTRY.md, flows/, gates/, templates/)
└── .claude/
    ├── skills/                    ← copy every folder from skillvane/skills/*/ here (flattened)
    │   ├── code-generator/SKILL.md
    │   ├── java-spring-boot/SKILL.md
    │   └── …
    └── commands/
        └── vane.md                ← optional: /vane slash command (below)
```

### Steps
1. `cp skillvane/adapters/generated/CLAUDE.md ./CLAUDE.md`
2. Copy skills flat (PowerShell / bash):
   ```powershell
   New-Item -ItemType Directory -Force .claude\skills | Out-Null
   Get-ChildItem skillvane\skills\*\* -Directory | ForEach-Object { Copy-Item $_.FullName .claude\skills\ -Recurse -Force }
   ```
   ```bash
   mkdir -p .claude/skills && cp -r skillvane/skills/*/* .claude/skills/
   ```
3. Start Claude Code in the repo and type `/vane help`.

### Optional `/vane` command — `.claude/commands/vane.md`
```markdown
---
description: Run a SkillVane command (help, list, use, flow, lens init, gate, forge, lint, handoff, adr, readme)
---
Act as the SkillVane Navigator defined in skillvane/AGENT.md. Execute this SkillVane command: $ARGUMENTS
```

### Optional sub-agents
Flow stages can run as Claude Code sub-agents (`.claude/agents/<name>.md`) — e.g. a `vane-reviewer`
sub-agent whose prompt is "Apply skills/core/code-reviewer and gates/*. Report only." This gives the review an
independent context.

## Claude desktop / web (Projects)
1. Create a Project → add `AGENT.md`, `REGISTRY.md`, your Lens, the gates and the skills you use most as
   project files.
2. Project instructions: paste `adapters/generated/chatgpt-instructions.md` (it is tool-neutral).
3. Or upload individual skills via the app's skills settings if your plan supports custom skills.
