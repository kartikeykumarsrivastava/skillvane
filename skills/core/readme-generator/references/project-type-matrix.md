# Project-type → README section matrix

✅ required · ➕ recommended · — omit

| Section | Service / API | Library / SDK | CLI | Front-end app | Data / ML pipeline | Monorepo root |
|---|---|---|---|---|---|---|
| Title, badges, one-liner | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Table of contents | ✅ | ➕ | ➕ | ✅ | ✅ | ✅ |
| Overview | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Features | ✅ | ✅ | ✅ | ✅ | ➕ | — |
| Architecture (Mermaid) | ✅ | — | — | ➕ | ✅ | ✅ (packages map) |
| Tech stack | ✅ | ✅ | ➕ | ✅ | ✅ | ✅ |
| Prerequisites | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Quick start | ✅ run | ✅ install | ✅ install | ✅ run | ✅ run | ✅ bootstrap |
| Configuration table | ✅ | ➕ | ✅ flags | ✅ | ✅ | — (per package) |
| Usage | ✅ curl/HTTP + API docs link | ✅ code snippet | ✅ command examples | ✅ walkthrough | ✅ run + outputs | ✅ links to packages |
| Project structure | ✅ | ➕ | ➕ | ✅ | ✅ | ✅ |
| Testing | ✅ | ✅ | ✅ | ✅ | ✅ (data/model eval) | ✅ |
| Build & deployment | ✅ | ✅ publish | ✅ release | ✅ | ✅ schedule | ✅ |
| Observability | ✅ | — | — | ➕ | ✅ | — |
| Troubleshooting | ✅ | ➕ | ✅ | ➕ | ✅ | ➕ |
| Security | ✅ | ➕ | ➕ | ✅ | ✅ | ✅ |
| Contributing / Changelog / License / Maintainers | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

## Extra sections by context
| Context | Add |
|---|---|
| BFSI / regulated (`bfsi-compliance-guard` active) | "Compliance & Data Handling": data classes, audit trail, PII masking, maker-checker, retention — no legal claims |
| GenAI / RAG (`genai-rag-builder` active) | "Models & Prompts": model ids via config, prompt location, eval command, cost/limits, data sent to providers |
| Event-driven | "Events": produced/consumed topics or queues with schema links |
| Database migrations | "Database": migration tool, how to run/rollback |
| Sub-module in a monorepo | Short README linking to root; only module-specific run/config/test |
