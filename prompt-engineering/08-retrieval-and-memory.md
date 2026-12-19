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

Grounding ties the answer to supplied sources. Simplest hallucination cut; base of every RAG app.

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

Stronger: **quote first, then answer**. Model extracts relevant quotes into `<quotes>`, answers only from them → unsupported claims easy to spot.

## Classic RAG vs agentic search vs just-in-time

| Approach | How it works | Good for | Weakness |
| --- | --- | --- | --- |
| **Pre-retrieval (classic RAG)** | Embed query, fetch top-k chunks, put in prompt *before* the model runs | Q&A over a fixed knowledge base, low latency | One retrieval attempt; bad chunks → bad answers |
| **Agentic search** | Model gets search tools (grep, vector search, web, SQL), decides what to search, reads, searches again | Complex questions, codebases, research | More calls, slower, needs step limits |
| **Just-in-time (JIT) retrieval** | Lightweight **references** (file paths, ids, URLs) in context; load full content only when needed | Large corpora, long-running agents | Model must know the references exist |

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

Instead of pasting 50 files:

```
<available_files>
src/auth/login.ts       (login flow, 320 lines)
src/auth/session.ts     (session tokens, 180 lines)
src/billing/invoice.ts  (invoice generation, 540 lines)
</available_files>
Use read_file(path) to open what you need.
```

How coding agents work: paths and names in context, files read only when needed.

### Retrieval tuning checklist

- **Chunk on natural boundaries** (headings, functions), not fixed character counts.
- **Store metadata** (date, source, tenant, access level) and **filter** on it.
- **Hybrid search** (keyword + vector), then **rerank**.
- **Over-retrieve** (k=20), rerank, keep best 3 to 5.
- **Measure retrieval** separately from answers (file 10).

## Memory and state

Model is **stateless**: every call starts from zero. "Memory" = whatever your system writes down and loads back.

| Type | Scope | Example | Storage |
| --- | --- | --- | --- |
| Working memory | Current turn or task | Scratchpad, plan, to-do list | In context |
| Session memory | One conversation | Message history, compacted summary | In context / cache |
| Long-term memory | Across sessions | "User prefers TypeScript", past decisions | DB / vector store / files |
| Task state | Long agent runs | `progress.md`, test status, git commits | Files |

Memory rules:

- **Write deliberately.** Durable facts and preferences, not every message.
- **Retrieve only relevant memories**, not the whole store.
- **Date-stamp, allow corrections.** Stale or wrong memory = context poisoning across sessions.
- **Users can see and delete** what's remembered (privacy).
- **Progress file** for long tasks → a fresh context resumes where it stopped. Records:
  - what's done
  - what's next
  - open questions

## CLAUDE.md and AGENTS.md

**Project memory files** coding agents auto-load each session. `CLAUDE.md` → Claude Code; `AGENTS.md` → open convention, many agents.

Contents:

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

- **Short, high-signal.** Loaded every session → every line costs tokens and attention.
- **What the agent can't infer** from code:
  - commands
  - conventions
  - traps
- **Don't duplicate** the README or describe obvious structure.
- **Update** when the agent repeats a mistake twice.
- **Nested files** (e.g. `frontend/CLAUDE.md`) scope rules to part of the repo.
