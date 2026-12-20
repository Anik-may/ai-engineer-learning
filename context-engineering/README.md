# Context Engineering

Prompt engineering asks *"how do I word this?"*. Context engineering asks *"what should the model see at this step?"*: choosing, trimming, ordering and protecting everything that goes into the window. Code examples use LangChain / LangGraph (Python).

| # | File | Covers |
| --- | --- | --- |
| 01 | [Fundamentals](01-fundamentals.md) | Context vs prompt engineering, the window, context layer, sources, MCP |
| 02 | [State, History and Long Context](02-history-and-long-context.md) | Context rot, history compaction, external state, long documents, caching, budgeting |
| 03 | [Retrieval and Memory](03-retrieval-and-memory.md) | RAG vs agentic vs JIT retrieval, memory types, LangGraph memory, feedback loops |
| 04 | [Multi-Agent Context](04-multi-agent-context.md) | Isolation, briefing subagents, sharing patterns |
| 05 | [Failures, Security, Evaluation](05-failures-security-evaluation.md) | Failure modes, context security, evaluating context separately |

## In one minute

1. **The model only knows what's in the window.** Your code decides what that is.
2. **More context ≠ better.** Choose the smallest set of high-value tokens.
3. **Order matters.** Stable first (cacheable), long docs before the question, question last.
4. **Compact history** before it rots; keep ids and numbers verbatim.
5. **Retrieve, don't paste.** RAG for fixed knowledge, agentic/JIT for large or changing sources.
6. **Memory is written on purpose**, retrieved selectively, and can be wrong.
7. **Subagents keep context clean**, but only with a good brief.
8. **Access control lives in retrieval**, never in the prompt.
9. **Log and evaluate the context** separately from the answer.

## Skipped on purpose

- **Beginner topics** (explicit/implicit context, role and tone): covered in [prompt-engineering/](../prompt-engineering/).
- **Modus, DataHub, Atlan, PostHog:** data catalogs and product analytics platforms. Useful to know they exist (they can feed metadata or usage data into a context layer), but there's nothing context-engineering-specific to learn in them.
