---
name: readme-generator
description: Generates and maintains a standard, project-specific README.md whenever code for a project, service, module or library is generated — overview, features, architecture, tech stack, prerequisites, setup, configuration, usage, project structure, testing, deployment, troubleshooting, contributing and license — using only facts verified from the code and build files. Use when scaffolding a new project or module, when generated code adds or changes features, commands, configuration or APIs, or when asked to write or fix a README.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: core
  maturity: stable
  triggers: [readme, "readme.md", "project documentation", "getting started", scaffold, "new project", "new service"]
  applies-when: "A project/module is created, or a change alters features, commands, configuration, dependencies, APIs or structure"
  inputs:
    - code: generated or existing project files (build file, entry point, config, folder tree)
    - lens: PROJECT.lens.md (stack, versions, commands, license, owners)
    - change: what was added/changed in this session (for README updates)
  outputs:
    - readme: README.md at the project/module root (full file when new, diff when updating)
    - readme-report: section checklist with ✅ / ⚠️ / n/a
  pairs-with: [code-generator, doc-writer, commit-crafter]
  gates: [definition-of-done, security, hallucination]
  min-tier: T1
  references: [references/README.template.md, references/project-type-matrix.md]
---

# README Generator

## Mission
Every project SkillVane helps build ships with a README that lets a new developer understand, run, test and
change it in **under 15 minutes** — without asking anyone — and that stays true as the code changes.

## When to use
- **Always** at the end of scaffolding a new project, microservice, library, CLI or front-end app.
- When generated code changes anything a README documents: features, endpoints, commands, env vars/config,
  dependencies, ports, folder structure, prerequisites.
- When the user asks to create, improve or standardise a README.

## When not to use
- Inline code comments or API reference generation → `doc-writer`.
- Operational runbooks for on-call → `doc-writer` (link the runbook from the README instead).

## Inputs
1. The **folder tree** (top 2–3 levels) — generate it from the files produced in this session or ask for it.
2. The **build file** (`pom.xml`, `build.gradle`, `pyproject.toml`, `package.json`, `go.mod` …) — source of truth
   for language version, dependencies and commands.
3. **Entry point and config** (`application.yml`, `.env.example`, `settings.py`, `Dockerfile`, CI file).
4. The **Lens** — project name, purpose, owners, license, conventions.
5. If any of these are missing, ask once; otherwise mark the dependent section ⚠️ with `<!-- TODO: verify -->`.

## Procedure
1. **Detect the project type** (service/API, library/SDK, CLI, front-end app, data/ML pipeline, monorepo) and
   select sections with `references/project-type-matrix.md`.
2. **Harvest facts — never invent them:**
   | Fact | Source |
   |---|---|
   | Name, one-line purpose | Lens → build file `name/description` |
   | Language & framework versions | Build file / Lens |
   | Run, test, build commands | Build tool wrapper, `scripts` in `package.json`, `Makefile`, CI file |
   | Env vars / config keys | `.env.example`, config classes, `application.yml` (names + defaults only) |
   | Ports, endpoints | Server config, controllers/routers, OpenAPI spec |
   | Structure | Actual folder tree |
   | License | `LICENSE` file / Lens |
3. **Fill `references/README.template.md`** in order. Remove sections marked n/a for the project type — never
   leave empty headings or template placeholders.
4. **Write copy-paste-ready commands** for Windows (PowerShell) *and* macOS/Linux when they differ
   (e.g. `mvnw.cmd` vs `./mvnw`).
5. **Add one architecture view**: a Mermaid diagram (component or flowchart) of the main parts and external
   dependencies; keep ≤ 12 nodes.
6. **Add a working usage example**: a `curl`/HTTP example for APIs, a code snippet for libraries, a command for
   CLIs, a screenshot placeholder description for UIs.
7. **Document configuration** as a table: `Variable | Required | Default | Description` — names only, never
   real values or secrets.
8. **Sync check (updates):** when changing an existing README, diff it against the change set; update only
   affected sections and the "Last updated" line. Keep the author's custom sections intact.
9. **Self-verify** with the quality checklist and emit the README report.
10. Also create **`.env.example`** (if env vars exist and the file is missing) and mention `LICENSE` /
    `CONTRIBUTING.md` / `CHANGELOG.md` if absent — propose them, don't silently create legal files.

## Output
1. `#### README.md` — the full file in one fenced `markdown` block (new) or a unified diff (update), headed by its
   path (e.g. `claims-service/README.md`).
2. `#### README report`:
   | Section | Status | Source / note |
   |---|---|---|
   | Quick start | ✅ | commands from `pom.xml` + `mvnw` |
   | Configuration | ⚠️ | `DB_URL` default not found — verify |

## Quality checklist
- [ ] A newcomer can go from `git clone` to a running app and green tests using only the README.
- [ ] Every command exists in the build file/scripts; every path exists in the tree; every env var exists in code.
- [ ] Versions match the build file and Lens exactly.
- [ ] No secrets, internal hostnames, real customer data or personal tokens.
- [ ] No unfilled `<placeholders>` or empty sections; TODO markers only where facts are genuinely unknown.
- [ ] Table of contents links work (anchors match headings).
- [ ] Badges only for things that actually exist (CI workflow, license file, coverage report).
- [ ] Plain, active language; headings in the standard order.

## Do not
- Do not invent features, endpoints, badges, URLs, metrics, screenshots or performance claims.
- Do not paste real credentials or connection strings — use `<your-value>` placeholders in examples.
- Do not copy README text from other projects; write it for this one.
- Do not duplicate long API references — link to OpenAPI/Swagger or `docs/`.
- Do not delete user-written sections when updating.

## Examples
**Input:** Scaffolded `claims-service` (Spring Boot 3.3, Java 21, Maven, PostgreSQL, port 8080, env vars `DB_URL`,
`DB_USER`, `DB_PASSWORD`).
**Output (excerpt):**
````markdown
## Quick start
```bash
git clone <repo-url> && cd claims-service
cp .env.example .env          # fill in DB_* values
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```
Open http://localhost:8080/actuator/health → `{"status":"UP"}`
````

## References
- `references/README.template.md` — always: the standard section skeleton.
- `references/project-type-matrix.md` — step 1: which sections apply to which project type.
