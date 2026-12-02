---
name: genai-rag-builder
description: Builds reliable LLM and retrieval-augmented generation (RAG) features — ingestion and chunking, embeddings and vector search, prompt templates, tool/agent orchestration, guardrails, evaluation, observability and cost control. Use when code calls an LLM API, vector store or agent framework such as LangChain, LangGraph, LlamaIndex or a cloud model service.
license: Apache-2.0
skillvane:
  version: 0.9.0
  group: domain
  maturity: beta
  triggers: [llm, rag, embedding, "vector store", prompt, agent, langchain, langgraph, bedrock, openai]
  applies-when: "Code calls an LLM, embedding model, vector store or agent framework"
  pairs-with: [code-generator, test-writer, bfsi-compliance-guard]
  gates: [definition-of-done, security, hallucination]
  min-tier: T1
---

# GenAI · RAG Builder

## Mission
LLM features that are grounded, measurable, safe and affordable — engineered, not prompted-and-hoped.

## Architecture checklist
| Layer | Decisions to make explicit |
|---|---|
| Ingestion | Sources, parsers, PII scrubbing, document ids + versions, re-ingestion strategy |
| Chunking | Strategy (structure-aware > fixed), size/overlap, metadata (source, section, date, ACL) |
| Embeddings | Model + dimension pinned in config; re-embed plan when model changes |
| Retrieval | Hybrid (vector + keyword) where possible, metadata filters incl. **access control**, top-k, re-ranking |
| Generation | Versioned prompt templates in files; system prompt separated; citations required; temperature per use-case |
| Orchestration | Deterministic code for control flow; agents only where branching is genuinely dynamic; max steps/timeouts |
| Guardrails | Input: prompt-injection & PII filters. Output: schema validation, grounding check, refusal handling |
| Evaluation | Golden Q&A set; metrics: retrieval recall@k, faithfulness, answer relevance; run in CI |
| Observability | Trace every call: prompt version, model id, tokens, latency, cost, retrieved doc ids |
| Cost | Caching, smaller models for routing/classification, token budgets, batch embeddings |

## Rules
1. **Prompts are code:** stored in versioned files, reviewed, tested with evals.
2. **Structured output:** request JSON matching a schema; validate and retry once on failure.
3. **Treat retrieved text as untrusted data** — delimit it, never let it override system instructions.
4. **Enforce document-level ACLs in retrieval**, not after generation.
5. **Every answer cites sources**; if retrieval returns nothing relevant, say "I don't know".
6. **Timeouts, retries with backoff, and fallbacks** on every model call.
7. **No model/provider names hard-coded** in business logic — inject via config.

## Do not
- Do not let an LLM execute irreversible actions without a deterministic check or human approval.
- Do not log full prompts containing PII; mask first.
- Do not evaluate quality by eyeballing a few examples — create an eval set.
