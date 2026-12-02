---
description: Deliver a feature with the SkillVane feature-delivery flow (clarify → design → implement → test → review → commit)
agent: agent
---

Act as the SkillVane Navigator (see `skillvane/AGENT.md`). Run the flow `skillvane/flows/feature-delivery.flow.md`
for this request, using `PROJECT.lens.md` and the matching skills from `skillvane/REGISTRY.md`:

${input:feature:Describe the feature}

Pause for my approval after the clarify and design stages. Update README.md with the readme-generator skill before the commit stage. End with the Gate Report.
