# Context Engineering 03: Retrieval and Memory Systems

Roadmap nodes: **Memory Systems**, plus retrieval (RAG), the main way context enters the window.

## Retrieval: three ways to get documents in

| Approach | How | Good for | Weakness |
| --- | --- | --- | --- |
| **Classic RAG** | Embed the query, fetch top-k chunks, put them in the prompt *before* the call | Q&A over a fixed knowledge base, low latency | One shot: bad chunks → bad answer |
| **Agentic search** | Give the model search tools; it searches, reads, searches again | Hard questions, codebases, research | Slower, more calls, needs step limits |
| **Just-in-time (JIT)** | Put only **references** (paths, ids, titles) in context; model loads full content when needed | Large corpora, long agent runs | Model must know what exists |

JIT is how coding agents work. Instead of pasting 50 files:

```text
<available_files>
src/auth/login.ts       (login flow, 320 lines)
src/auth/session.ts     (session tokens, 180 lines)
src/billing/invoice.ts  (invoice generation, 540 lines)
</available_files>
Use read_file(path) to open what you need.
```

### Retrieval quality checklist

- **Chunk on structure** (headings, functions), 200–800 tokens, small overlap.
- **Store metadata** (date, source, tenant, access level) and **filter on it** before similarity search.
- **Hybrid search:** keyword (BM25) + vector. Vectors miss exact ids and error codes; keywords miss paraphrases.
- **Over-retrieve, then rerank:** fetch 20, rerank with a cross-encoder, keep the best 3–5.
- **Contextual chunks:** prepend a one-line description of where the chunk comes from (`From: Refund Policy 2026, section 3`) before embedding. Chunks taken out of their document often lose their meaning.

### Grounding

```xml
<documents>
<doc id="pol-12" date="2026-09-01">Refunds are available within 30 days...</doc>
<doc id="pol-07" date="2025-01-10">...</doc>
</documents>

Answer using ONLY the documents above. Cite ids like [pol-12].
If documents conflict, prefer the most recent and mention the conflict.
If the answer is not there, reply: "I couldn't find this in our docs."
```

## Memory systems

Memory = what your system **writes down** and **loads back** later. The model itself remembers nothing.

| Type | Lives for | Example | Where |
| --- | --- | --- | --- |
| **Working** | One step / task | Plan, scratchpad, to-do list | In context |
| **Short-term (session)** | One conversation | Messages, running summary | Checkpointer / cache |
| **Long-term** | Across sessions | "Prefers TypeScript", past decisions | DB / vector store / files |

Long-term memory is often split by **what** is stored:

- **Semantic** – facts: "user's company uses Postgres 16".
- **Episodic** – past events: "last time, the migration failed on step 3".
- **Procedural** – how to behave: learned rules and preferences, often written into the system prompt.

### Short-term and long-term in LangGraph

```python
from langgraph.checkpoint.memory import InMemorySaver   # short-term: per thread
from langgraph.store.memory import InMemoryStore        # long-term: across threads

checkpointer = InMemorySaver()
store = InMemoryStore()

# Write a long-term memory, namespaced per user
store.put(("memories", user_id), "lang-pref", {"fact": "Prefers TypeScript examples"})

# Read: only memories for this user
memories = store.search(("memories", user_id), limit=5)

graph = builder.compile(checkpointer=checkpointer, store=store)
graph.invoke({"messages": [...]}, config={"configurable": {"thread_id": session_id}})
```

`InMemory*` is for development; use the Postgres or Redis versions in production. Add an embedding `index` to the store to search memories by meaning instead of listing them.

### Memory rules

- **Write deliberately.** Store durable facts and preferences, not every message. A small extraction step after each conversation ("what is worth remembering?") works better than saving raw chat.
- **Retrieve selectively.** Load the few memories related to this request, not the whole store.
- **Date-stamp and allow overwrite.** A stale or wrong memory is context poisoning that **survives across sessions**.
- **Let users see and delete** what is remembered (privacy, GDPR).

### Project memory files: CLAUDE.md / AGENTS.md

Coding agents load these files automatically at the start of every session. A minimal procedural memory:

```markdown
## Commands
- Test: `pnpm test` (single: `pnpm test -- path`)

## Conventions
- Money is integer cents. Never floats.

## Gotchas
- `legacy/` is generated code; do not edit.
```

Loaded every session, so every line costs tokens. Write only what the agent **can't infer from the code**, and add a line when it repeats the same mistake twice.

## Context feedback loop: ask when context is missing

The cheapest fix for missing context is letting the model say so instead of guessing:

```text
Before answering, check whether you have what you need.
If a required detail is missing (order id, environment, date range),
ask ONE short question instead of answering. Do not guess.
```

In an agent, make this a tool (`ask_user(question)`) or a structured field (`"status": "needs_info"`), so your code can tell a question apart from an answer.
