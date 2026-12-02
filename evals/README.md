# 🧪 SkillVane Evals

Evals are Markdown test cases that check a skill still behaves as designed after you edit it — or after you
switch AI tools or models.

## Running an eval (manual, any tool)
1. Load `AGENT.md`, the Lens named in **Given**, and the skill under test.
2. Paste the **When** prompt.
3. Score each **Then (must)** and **Then (must not)** line: pass / fail.
4. Record results in the table at the bottom of the eval file with tool + model + date.

## Scoring
- A skill is **release-ready** when all `blocker` evals pass and ≥ 90 % of `major` evals pass.
- Re-run evals whenever the skill's MAJOR or MINOR version changes, or the team switches model.

## Tip — LLM-as-judge
Give a second AI session the eval file and the first session's answer and ask it to score each line with
evidence quotes. Spot-check its judgments by hand.
