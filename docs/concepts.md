# Concepts

SkillVane has six moving parts. Understand these and you understand the whole system.

```
                 ┌─────────────── PROJECT.lens.md (your context) ───────────────┐
                 │                                                              │
 request ──► 🧭 Navigator ──► routes ──► 🔹 Skill  ─┐                              │
                 │                  └──► 🔀 Flow = skill → skill → skill ─────┤
                 │                                                              ▼
                 └────────────────────────────────────────────► 🚦 Gates ──► Gate Report
```

## 🔹 Skill
A folder with a `SKILL.md`: a focused, reusable unit of expertise ("write tests the way our team does").
Skills have **contracts** (inputs/outputs), **boundaries** (when to use / not use) and **hard rules** (Do not).

Skills come in four groups:
- **core** — engineering activities independent of language (design, test, review, debug …)
- **stacks** — how code is written in a particular technology (Spring Boot, FastAPI, React …)
- **domain** — constraints from a business domain (BFSI compliance, GenAI/RAG …)
- **meta** — skills about skills (forge, lint)

## 🧭 Navigator
The always-loaded agent prompt (`AGENT.md`). It knows the registry, picks skills with a scored routing
algorithm, composes them (core + stack + domain), enforces the autonomy tier and prints the Gate Report.

## 🔀 Flow
A named pipeline of skills with typed hand-offs and human **checkpoints**. Like a CI pipeline for
thinking: clarify → design → implement → test → review → commit.

## 🔍 Lens
Your project's context in one file: stack and versions, architecture style, naming, banned libraries,
test strategy, compliance requirements and the default autonomy tier. Skills never contradict the Lens.

## 🚦 Gate
A checklist the agent must pass before returning work. Results are shown as ✅ / ⚠️ / ❌ with evidence.
Gates turn "looks fine" into "verified, with caveats listed".

## 🪜 Tier
How autonomous the agent is allowed to be: T0 Advise, T1 Draft, T2 Pair, T3 Autopilot.

## Precedence
When guidance conflicts: **user's explicit instruction > domain skill > Lens > stack skill > core skill**.
Security and compliance hard rules are never overridden silently — a deviation is always reported.
