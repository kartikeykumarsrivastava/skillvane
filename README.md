<div align="center">

# 🧭 SkillVane

### Steer any AI coding assistant with portable, expert skills

*A vane turns raw wind into direction. SkillVane turns a general AI model into a focused engineering expert.*

`Markdown-only` · `Agent Skills compatible` · `Works with Claude · ChatGPT · GitHub Copilot · Cursor · Gemini · Codex`

</div>

---

## Why "SkillVane"?

A weather vane shows where the wind is going, and the vanes in a turbine turn raw airflow into useful work.
SkillVane does the same for AI coding assistants. It takes one general-purpose model and steers each request to
**specialised, repeatable, auditable capabilities**: a requirements analyst, a solution designer, a
Spring Boot engineer, a test author, a security auditor, a BFSI compliance guard. Each one is a plain
Markdown file that the model loads only when it needs it.

No SDK. No runtime. No vendor lock-in. **If your AI tool can read Markdown, it can run SkillVane.**

---

## What you get

| Building block | What it is | Where |
|---|---|---|
| 🧭 **Navigator** | The master agent prompt that discovers, selects, chains and quality-checks skills | [`AGENT.md`](AGENT.md) |
| 🔹 **Skills** | Self-contained expertise packs (`SKILL.md` + optional references) | [`skills/`](skills/) |
| 🔀 **Flows** | Multi-skill pipelines (e.g. *feature delivery*, *bug fix*, *legacy modernisation*) | [`flows/`](flows/) |
| 🔍 **Lenses** | Your project's context (stack, conventions, constraints) that every skill reads first | [`lenses/`](lenses/) |
| 🚦 **Gates** | Quality gates the agent must pass before it hands work back | [`gates/`](gates/) |
| 🔌 **Adapters** | Exact setup for each AI tool + ready-to-drop files | [`adapters/`](adapters/) |
| 🧪 **Evals** | Markdown test cases that prove a skill behaves as designed | [`evals/`](evals/) |
| 🧰 **Templates** | Blank skill, flow, lens, ADR and handoff templates | [`templates/`](templates/) |
| 📜 **Spec** | The SkillVane Skill Specification v1.0 (a superset of the open Agent Skills format) | [`SPEC.md`](SPEC.md) |
| 📇 **Registry** | Catalogue of every skill and its triggers — the agent's index | [`REGISTRY.md`](REGISTRY.md) |

---

## How SkillVane improves on a plain skills folder

The open **Agent Skills** format gives you a folder with a `SKILL.md` (name + description + instructions) and
progressive loading: *discover → activate → execute*. SkillVane keeps 100 % of that — every SkillVane skill is a valid
Agent Skill — and adds the things real software teams need:

1. **🧭 A Navigator, not just a pile of skills.** An explicit routing algorithm decides which skill(s) to load,
   in what order, and what to do when none match.
2. **🔀 Flows (skill pipelines).** Skills chain with typed hand-offs: the output contract of one is the
   input contract of the next.
3. **🔍 Lenses (project context).** Write your stack, conventions and "never do" rules once; every skill
   honours them. No more repeating "we use Java 21 and Lombok is banned" in every prompt.
4. **🚦 Quality gates.** Definition of Done, security and anti-hallucination gates that the agent self-checks
   and reports in a visible **Gate Report**.
5. **📐 Contracts.** Each skill declares `inputs`, `outputs`, `depends-on` and `gates` in frontmatter — so
   skills are composable and reviewable like APIs.
6. **🪜 Autonomy tiers.** `T0 Advise` → `T3 Autopilot`. You choose how much the agent may change on its own.
7. **🔌 Universal adapters.** One source of truth, rendered into `CLAUDE.md`, `AGENTS.md`,
   `.github/copilot-instructions.md`, Cursor rules or ChatGPT Project instructions.
8. **🧪 Markdown evals.** Given/When/Then scenarios with pass criteria, so you can regression-test a skill
   after editing it.
9. **🛠️ Meta-skills.** `skill-forge` writes new skills for you; `skill-linter` validates them against the spec.
10. **🏦 Domain packs.** A BFSI compliance guard (audit trail, PII masking, maker-checker, explainability)
    and a GenAI/RAG builder ship out of the box.

---

## Quick start (5 minutes)

```text
1. Copy the `skillvane/` folder into your repository root (or keep it in a shared location).
2. Copy lenses/PROJECT.lens.md → your repo root as PROJECT.lens.md and fill it in.
3. Pick your tool in adapters/ and follow its 3-step setup:
     Claude Code / Claude.ai  → adapters/claude.md
     ChatGPT                  → adapters/chatgpt.md
     VS Code + GitHub Copilot → adapters/copilot-vscode.md
     Cursor / Windsurf        → adapters/cursor-windsurf.md
     Codex / Gemini / others  → adapters/agents-md-universal.md
4. Ask for work in plain language, or use a SkillVane command:
     /vane flow feature-delivery "Add premium recalculation endpoint"
5. Read the Gate Report at the end of every answer.
```

### Your first conversation

> **You:** Add an endpoint that returns a customer's active policies, paginated.
>
> **Agent (SkillVane Navigator):**
> `🧭 SkillVane · Lens: PROJECT.lens.md · Flow: feature-delivery · Skills: requirement-clarifier → solution-designer → java-spring-boot → test-writer → code-reviewer · Tier: T2`
> 1. Two clarifying questions (sort order? include lapsed policies?) …
> 2. Design note + API contract …
> 3. Code, tests …
> 4. 🚦 Gate Report: DoD ✅ · Security ✅ · Hallucination ✅ · BFSI ⚠️ (PII field `panNumber` masked in logs — confirm)

---

## Folder map

```text
skillvane/
├── README.md                 ← you are here
├── AGENT.md                  ← the Navigator (system prompt for any AI tool)
├── SPEC.md                   ← SkillVane Skill Specification v1.0
├── REGISTRY.md               ← skill catalogue + trigger index
├── CHANGELOG.md
├── docs/                     ← concepts, authoring guide, command cheat-sheet
├── lenses/                   ← project context templates + example
├── skills/
│   ├── core/                 ← language-agnostic engineering skills
│   ├── stacks/               ← Java/Spring Boot, Python/FastAPI, React/TS
│   ├── domain/               ← BFSI compliance guard, GenAI RAG builder
│   └── meta/                 ← skill-forge, skill-linter
├── flows/                  ← multi-skill pipelines
├── gates/                    ← quality gates
├── adapters/                 ← per-tool setup + generated drop-in files
├── templates/                ← blank templates
└── evals/                    ← skill test scenarios
```

---

## Design principles

| Principle | Meaning |
|---|---|
| **Markdown is the runtime** | Everything is human-readable, diff-able, reviewable in a PR. |
| **Load late, load little** | Only names + descriptions are always in context; bodies load on demand. |
| **Context before code** | No skill writes code before reading the Lens. |
| **Contracts over vibes** | Every skill states what it needs and what it produces. |
| **Prove it** | Every answer ends with a Gate Report. Unknowns are declared, never invented. |
| **Human in the loop by default** | Default autonomy tier is `T1 Draft`; you opt into more. |

---

## License

Released under the Apache-2.0 licence. Skills you author are yours.
