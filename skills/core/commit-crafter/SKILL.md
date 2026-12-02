---
name: commit-crafter
description: Writes Conventional Commit messages, pull request descriptions and changelog entries from a diff, linking tickets and calling out breaking changes. Use when committing, opening a PR or preparing release notes.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: core
  maturity: stable
  triggers: ["commit message", "pr description", "changelog entry", "release notes"]
  inputs:
    - diff: staged changes or PR diff
    - ticket: optional id/link
  outputs:
    - commit: conventional commit message
    - pr: PR description
  min-tier: T1
---

# Commit Crafter

## Mission
A history that explains *why* the code changed, so reviewers, auditors and future maintainers never have to guess.

## When to use
- Committing a change, opening a PR, or preparing release notes.

## When not to use
- Squash-merging someone else's PR without seeing its diff — ask for the diff first.

## Procedure
1. Classify the change: `feat | fix | refactor | perf | test | docs | build | ci | chore | revert`.
2. Choose a scope from the module/package name in the Lens.
3. Subject: imperative, ≤ 72 chars, no trailing period. `feat(claims): add status webhook`
4. Body: *why* the change was made and what alternatives were rejected; wrap at 72.
5. Footer: `Refs: ABC-123`; `BREAKING CHANGE: <what + migration>` when contracts change.
6. PR description template:

```markdown
## What
## Why
## How (key decisions)
## Testing        — commands run, cases covered
## Risk & rollback
## Checklist      — [ ] tests [ ] docs [ ] migration [ ] security reviewed
```

## Do not
- Do not write "fix stuff", "update", "WIP" as subjects.
- Do not hide a breaking change in the body without the `BREAKING CHANGE:` footer.
- Do not include secrets, internal hostnames or customer data in messages.
