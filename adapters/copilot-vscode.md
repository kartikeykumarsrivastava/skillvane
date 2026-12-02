# Adapter — GitHub Copilot (VS Code, Copilot CLI, cloud agent)

Recent Copilot versions support the open Agent Skills standard, custom instructions, prompt files and custom
agents. SkillVane uses all four.

```text
your-repo/
├── AGENTS.md                               ← optional, adapters/generated/AGENTS.md
├── PROJECT.lens.md
├── skillvane/                                  ← this pack
└── .github/
    ├── copilot-instructions.md             ← adapters/generated/copilot-instructions.md (always-on)
    ├── skills/                             ← flattened copy of skillvane/skills/*/*
    │   ├── code-generator/SKILL.md
    │   └── …
    ├── agents/
    │   └── skillvane.agent.md                  ← adapters/generated/skillvane.agent.md (SkillVane Navigator agent)
    ├── prompts/
    │   └── vane-feature.prompt.md         ← /vane-feature in chat
    └── instructions/                       ← optional path-scoped rules
        └── java.instructions.md
```

## Steps
1. Copy `generated/copilot-instructions.md` → `.github/copilot-instructions.md`.
2. Copy skills flat into `.github/skills/`:
   ```powershell
   New-Item -ItemType Directory -Force .github\skills | Out-Null
   Get-ChildItem skillvane\skills\*\* -Directory | ForEach-Object { Copy-Item $_.FullName .github\skills\ -Recurse -Force }
   ```
3. Copy `generated/skillvane.agent.md` → `.github/agents/` and `generated/vane-feature.prompt.md` → `.github/prompts/`.
4. In VS Code Copilot Chat choose **Agent** mode, pick the **SkillVane** agent, and ask for work. Run
   **Chat: Open Customizations** to confirm the skills were discovered.

## Path-scoped stack rules (optional)
`.github/instructions/java.instructions.md`:
```markdown
---
applyTo: "**/*.java"
---
Follow skillvane/skills/stacks/java-spring-boot/SKILL.md and PROJECT.lens.md for all Java code.
```

## If your Copilot version has no skills support
Keep `copilot-instructions.md` + the SkillVane agent; it tells Copilot to read `skillvane/REGISTRY.md` and open skills by
path. Use `#file:skillvane/skills/...` references in chat to attach a skill manually.
