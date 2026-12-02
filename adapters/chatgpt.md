# Adapter — ChatGPT (Projects or Custom GPT)

ChatGPT has no repository file system, so SkillVane runs through uploaded files + instructions.

## Option A — ChatGPT Project (recommended for a team project)
1. Create a Project, e.g. "Claims Core — SkillVane".
2. **Instructions:** paste `generated/chatgpt-instructions.md`.
3. **Files:** upload `AGENT.md`, `REGISTRY.md`, `PROJECT.lens.md`, all `gates/*.md`, the flows you use and
   the `SKILL.md` files for your stack (≈ 10–15 files is a good set).
4. In chat: `/vane help`.

## Option B — Custom GPT (shareable across your org)
1. Create a GPT → *Configure*.
2. **Instructions:** paste `generated/chatgpt-instructions.md` (short enough for the instruction limit).
3. **Knowledge:** upload the same files as above. Consider merging all skills into one `skillvane-skills.md` if
   you hit file-count limits (keep each skill under a `# skill: <name>` heading).
4. Conversation starters: `/vane help`, `/vane lens init`, `/vane flow feature-delivery`, `/vane use code-reviewer`.

## Working with code
Paste or attach the files you want changed. The Navigator will ask for any file it needs by exact path
rather than guessing.
