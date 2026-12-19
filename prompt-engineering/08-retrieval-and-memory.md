# Prompt Engineering 08: Retrieval and Memory

Roadmap nodes, under **Managing Context**:

- **Retrieval**
  - Context Grounding
  - Agentic Search
  - Just-in-Time Retrieval
- **Memory**
  - Memory & State
  - CLAUDE.md & AGENTS.md

## Grounding

Grounding ties the answer to supplied sources. It's the simplest way to cut down hallucinations and the base of every RAG app.

```xml
<documents>
<doc id="pol-12" date="2026-09-01">Refunds are available within 30 days...</doc>
<doc id="pol-07" date="2025-01-10">...</doc>
</documents>

Answer the question using ONLY the documents above.
- Quote the sentence you rely on and cite its id, e.g. [pol-12].
- If documents conflict, prefer the most recent date and mention the conflict.
- If the answer is not in the documents, reply: "I couldn't find this in our docs."

<question>{{question}}</question>
```

Stronger variant: **quote first, then answer**. The model extracts the relevant quotes into `<quotes>`, then answers only from those quotes. This makes unsupported claims easy to spot.

## Classic RAG vs agentic search vs just-in-time

| Approach | How it works | Good for | Weakness |
| --- | --- | --- | --- |
| **Pre-retrieval (classic RAG)** | Embed the query, fetch the top-k chunks, put them in the prompt *before* the model runs | Q&A over a fixed knowledge base, low latency | One retrieval attempt. Bad chunks give bad answers |
| **Agentic search** | The model gets search tools (grep, vector search, web, SQL) and decides what to search, reads results, and searches again | Complex questions, codebases, research | More calls, slower, needs step limits |
| **Just-in-time (JIT) retrieval** | Keep lightweight **references** (file paths, ids, URLs) in context and load the full content only when needed | Large corpora, long-running agents | The model must know the references exist |

### Agentic search prompt sketch

```
You can use: search_docs(query), read_doc(id), search_web(query).
Strategy:
1. Start with a broad search, then narrow down.
2. Read the most relevant 2-3 docs fully before answering.
3. If results disagree, search for a more recent or authoritative source.
4. Stop when you can answer with citations, or after 8 tool calls.
```

### JIT idea

Instead of pasting 50 files into the context:

```
<available_files>
src/auth/login.ts       (login flow, 320 lines)
src/auth/session.ts     (session tokens, 180 lines)
src/billing/invoice.ts  (invoice generation, 540 lines)
</available_files>
Use read_file(path) to open what you need.
```

This is how coding agents work: they keep paths and names in context and read files only when needed.

### Retrieval tuning checklist

- Chunk along natural boundaries (headings, functions), not fixed character counts.
- Store metadata (date, source, tenant, access level) and **filter** on it.
- Use hybrid search (keyword + vector), then **rerank**.
- Retrieve more than you need (k=20), rerank, and keep the best 3 to 5.
- Measure retrieval separately from the answers (file 10).

## Memory and state

The model is **stateless**: every call starts from zero. "Memory" is whatever your system writes down and loads back into context.

| Type | Scope | Example | Storage |
| --- | --- | --- | --- |
| Working memory | Current turn or task | Scratchpad, plan, to-do list | In context |
| Session memory | One conversation | Message history, compacted summary | In context / cache |
| Long-term memory | Across sessions | "User prefers TypeScript", past decisions | DB / vector store / files |
| Task state | Long agent runs | `progress.md`, test status, git commits | Files |

Memory rules:

- **Write memories deliberately.** Store durable facts and preferences, not every message.
- **Retrieve only memories relevant to the current request**, not the whole store.
- **Date-stamp memories and allow corrections.** A stale or wrong memory is context poisoning that lasts across sessions.
- **Let users see and delete** what is remembered (privacy).
- For long tasks, have the agent keep a **progress file** so a fresh context can pick up where it stopped. It records:
  - what's done
  - what's next
  - open questions

## CLAUDE.md and AGENTS.md

These are **project memory files** that coding agents load automatically at the start of each session. `CLAUDE.md` is read by Claude Code, and `AGENTS.md` is an open convention read by many agents.

What to put in them:

```markdown
# Project: invoice-service

## Commands
- Test: `pnpm test` (single: `pnpm test -- path`)
- Lint: `pnpm lint --fix`

## Architecture
- `src/api` HTTP handlers; `src/core` business logic (no I/O here)
- Money is always integer cents. Never use floats.

## Conventions
- Feature branches; conventional commits.
- New endpoints need an integration test in `tests/api`.

## Gotchas
- `legacy/` is generated code; do not edit.
```

Rules:

- **Short and high-signal.** It's loaded on every session, so every line costs tokens and attention.
- Include what the agent **can't infer** from the code:
  - commands
  - conventions
  - traps
- Don't duplicate the README or describe obvious structure.
- Update it when the agent makes the same mistake twice.
- Nested files (for example `frontend/CLAUDE.md`) let you scope rules to one part of the repo.
