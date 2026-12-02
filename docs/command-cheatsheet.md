# SkillVane Command Cheat-Sheet

Commands work in any chat-style AI tool once `AGENT.md` is loaded. In tools that support native
slash-commands / prompt files, the adapters also install them as real commands.

| You type | What happens |
|---|---|
| `/vane help` | Command list + top skills |
| `/vane list stacks` | Lists stack skills |
| `/vane lens init` | 10-question interview → generates `PROJECT.lens.md` |
| `/vane use test-writer for OrderService` | Forces one skill |
| `/vane flow feature-delivery "Add claim status webhook"` | Runs the full pipeline with checkpoints |
| `/vane flow bug-fix` + paste stack trace | Hypothesis-driven RCA → failing test → fix |
| `/vane tier T2` | Lets the agent edit files directly |
| `/vane gate security` | Re-runs only the security gate |
| `/vane explain` | Shows routing scores — why these skills were chosen |
| `/vane adr "Use RabbitMQ for async premium recalculation"` | ADR from template |
| `/vane readme services/claims` | Generates/refreshes the standard README for that module |
| `/vane handoff` | Session handoff for another tool/teammate |
| `/vane forge "Kafka consumer conventions"` | Drafts a new skill |
| `/vane lint skills/stacks/java-spring-boot` | Validates a skill |

## Natural-language equivalents

You never *have* to use commands. "Review this PR", "why is this throwing OptimisticLockException?",
"write tests for this class" all route automatically.
