# Changelog

All notable changes to SkillVane are recorded here. Format: [Keep a Changelog](https://keepachangelog.com), versioning: SemVer.

## [1.1.0] — 2026-12-02
### Added
- `readme-generator` core skill with a standard README template and a project-type section matrix.
- Navigator rule 9 and gate D9: a standard README is mandatory for new projects and for changes that affect documented behaviour.
- `readme` stage in feature-delivery, greenfield-service and legacy-modernization flows; conditional step in bug-fix.
- `/vane readme` command; "README standard" section in the Lens.
### Changed
- `doc-writer` no longer owns READMEs; it covers API docs, runbooks, inline docs and changelogs.

## [1.0.0] — 2026-12-02
### Added
- SkillVane Navigator agent (`AGENT.md`) with routing algorithm, autonomy tiers and Gate Report.
- SkillVane Skill Specification v1.0 (`SPEC.md`), backward-compatible with the open Agent Skills format.
- 10 core skills, 3 stack skills, 2 domain skills, 2 meta skills.
- 4 flows: feature-delivery, bug-fix, legacy-modernization, greenfield-service.
- 4 quality gates: definition-of-done, security, hallucination, bfsi-compliance.
- Adapters for Claude, ChatGPT, GitHub Copilot (VS Code), Cursor/Windsurf, and AGENTS.md-based tools.
- Templates (skill, flow, lens, ADR, handoff) and Markdown eval suite.
