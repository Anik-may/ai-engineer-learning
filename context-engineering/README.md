# Context Engineering

Prompt engineering asks *"how do I word this?"*. Context engineering asks *"what should the model see at this step?"*: choosing, trimming, ordering and protecting everything that goes into the context window. Code examples use LangChain / LangGraph (Python).

| # | File | Covers |
| --- | --- | --- |
| 01 | [Fundamentals](01-fundamentals.md) | Context vs prompt engineering, the window, context layer, sources |
| 02 | [State, History and Long Context](02-history-and-long-context.md) | Context rot, history, external state, long documents, caching, budgeting |
| 03 | [Retrieval and Memory](03-retrieval-and-memory.md) | RAG, agentic and JIT retrieval, grounding, memory types, LangGraph memory, feedback loop |
| 04 | [Multi-Agent Context](04-multi-agent-context.md) | Context isolation, subagent briefs, sharing patterns |
| 05 | [Failures, Security, Evaluation](05-failures-security-evaluation.md) | Failure modes, context security, evaluating context |

## Keyword index

Fast lookup: each keyword links to the section that covers it.

**01 Fundamentals**
[Context vs Prompt Engineering](01-fundamentals.md#context-vs-prompt-engineering) ·
[Context Window Anatomy](01-fundamentals.md#what-fills-the-context-window) ·
[Stateless Model](01-fundamentals.md#what-fills-the-context-window) ·
[Context Layer](01-fundamentals.md#what-is-a-context-layer) ·
[Context Logging](01-fundamentals.md#what-is-a-context-layer) ·
[Context Assembly](01-fundamentals.md#assembly-example) ·
[Context Sources & Trust](01-fundamentals.md#context-sources)

**02 State & Long Context**
[Context Rot](02-history-and-long-context.md#context-rot-why-just-send-everything-fails) ·
[Lost in the Middle](02-history-and-long-context.md#context-rot-why-just-send-everything-fails) ·
[Sliding Window](02-history-and-long-context.md#state-and-history) ·
[Context Compaction (Summary + Window)](02-history-and-long-context.md#context-compaction-summary--window) ·
[External Task State](02-history-and-long-context.md#external-state-agents) ·
[progress.md](02-history-and-long-context.md#external-state-agents) ·
[LangGraph Checkpointer](02-history-and-long-context.md#external-state-agents) ·
[Long-Context Processing](02-history-and-long-context.md#long-context-processing) ·
[Long-Document Placement](02-history-and-long-context.md#1-if-it-fits-send-it-whole-but-arrange-it-well) ·
[Quote First](02-history-and-long-context.md#1-if-it-fits-send-it-whole-but-arrange-it-well) ·
[Map-Reduce & Refine](02-history-and-long-context.md#2-if-it-doesnt-fit-or-fits-badly-split-it) ·
[Chunking](02-history-and-long-context.md#2-if-it-doesnt-fit-or-fits-badly-split-it) ·
[Prompt Caching](02-history-and-long-context.md#prompt-caching) ·
[Context Budgeting](02-history-and-long-context.md#context-budgeting)

**03 Retrieval**
[Classic RAG](03-retrieval-and-memory.md#retrieval-three-ways-to-get-documents-in) ·
[Agentic Search](03-retrieval-and-memory.md#retrieval-three-ways-to-get-documents-in) ·
[Just-in-Time Retrieval](03-retrieval-and-memory.md#retrieval-three-ways-to-get-documents-in) ·
[Metadata Filtering](03-retrieval-and-memory.md#retrieval-quality-checklist) ·
[Hybrid Search](03-retrieval-and-memory.md#retrieval-quality-checklist) ·
[Reranking](03-retrieval-and-memory.md#retrieval-quality-checklist) ·
[Contextual Chunks](03-retrieval-and-memory.md#retrieval-quality-checklist) ·
[Grounding & Citations](03-retrieval-and-memory.md#grounding)

**03 Memory Systems**
[Working, Short & Long-Term Memory](03-retrieval-and-memory.md#memory-systems) ·
[Semantic, Episodic & Procedural](03-retrieval-and-memory.md#memory-systems) ·
[Checkpointers & Stores](03-retrieval-and-memory.md#short-term-and-long-term-in-langgraph) ·
[Memory Extraction](03-retrieval-and-memory.md#memory-rules) ·
[Memory Rules](03-retrieval-and-memory.md#memory-rules) ·
[Project Memory Files](03-retrieval-and-memory.md#project-memory-files-claudemd--agentsmd) ·
[Context Feedback Loop](03-retrieval-and-memory.md#context-feedback-loop-ask-when-context-is-missing)

**04 Multi-Agent Context**
[Context Isolation](04-multi-agent-context.md#the-fix-context-isolation) ·
[Orchestrator & Subagents](04-multi-agent-context.md#the-fix-context-isolation) ·
[Multi-Agent Cost](04-multi-agent-context.md#the-cost) ·
[Subagent Briefs](04-multi-agent-context.md#giving-subagents-clear-instructions-the-brief) ·
[Return Values](04-multi-agent-context.md#sharing-patterns) ·
[Shared Scratchpads](04-multi-agent-context.md#sharing-patterns) ·
[Shared Stores](04-multi-agent-context.md#sharing-patterns) ·
[Handoffs](04-multi-agent-context.md#sharing-patterns) ·
[Structured Agent Outputs](04-multi-agent-context.md#sharing-patterns)

**05 Failures & Security**
[Poisoning, Distraction & Confusion](05-failures-security-evaluation.md#context-failure-modes) ·
[Context Clash](05-failures-security-evaluation.md#context-failure-modes) ·
[Missing Context](05-failures-security-evaluation.md#context-failure-modes) ·
[Indirect Prompt Injection](05-failures-security-evaluation.md#context-security) ·
[Access Control at Retrieval](05-failures-security-evaluation.md#context-security) ·
[Tenant Isolation](05-failures-security-evaluation.md#context-security) ·
[Untrusted MCP Servers](05-failures-security-evaluation.md#context-security) ·
[Lethal Trifecta](05-failures-security-evaluation.md#context-security)

**05 Context Evaluation**
[Context vs Generation Errors](05-failures-security-evaluation.md#context-evaluation) ·
[Retrieval Metrics](05-failures-security-evaluation.md#context-evaluation) ·
[Context Relevance](05-failures-security-evaluation.md#context-evaluation) ·
[Faithfulness](05-failures-security-evaluation.md#context-evaluation) ·
[Retrieval Test Sets](05-failures-security-evaluation.md#context-evaluation) ·
[Long-Session Tests](05-failures-security-evaluation.md#context-evaluation)

---

## Quick revision: every topic in short

### 01: Fundamentals

- **Context vs prompt engineering:** prompt engineering is about the wording of your instructions. Context engineering is about *everything* in the window (history, docs, tool results, memory), which your code rebuilds on every call. In an agent, your prompt may be only 3% of the window, so choosing the data matters more than wording.
- **What fills the context window:** the model is stateless and knows only its training plus this window. The window can have **7 components**: (1) system prompt, (2) tool definitions, (3) memory, (4) retrieved docs, (5) history, (6) tool calls + results, (7) the current message, plus space for the reply. Stable parts go first, the question last. All of it shares one token budget.
- **What is a context layer?** The code between your data and the model. Before each call it retrieves, filters, summarises, orders, fits to the budget and applies access control. Log what it sends, so you can tell a bad prompt from bad data.
- **Context sources:** user input, internal docs, databases/APIs, tool results, web search, history, long-term memory. Each differs in trust and freshness. For each one ask: is it needed, trusted, current, and worth its tokens?

### 02: State, History and Long Context

- **Context rot:** the more you send, the less attention each part gets. Details get missed, early rules weaken, old content gets in the way. This decline is called context rot.
- **State and history:** history is the message list your code re-sends each turn, so it grows every turn. Three ways to control it:
  - **Sliding window:** keep only the last N messages.
  - **Context compaction (summary + window):** summarise old turns, keep recent ones word for word. Compact at 70–80% of budget and keep ids and numbers exactly.
  - **External state:** keep the important facts (goal, plan, done, files changed) in a structured object or a `progress.md` file that your code owns, and build a short fresh prompt from it each step. In LangGraph, this is the graph state plus a checkpointer.
- **Long-context processing:**
  - **If it fits** (the whole document fits in the window): send it whole, but arrange it well. Put the document at the top and the question at the bottom, so the question is fresh when the model answers. Give each doc an id so answers can cite it. Ask the model to copy the exact supporting sentences first, then answer.
  - **If it doesn't fit:** split it with map-reduce (process chunks, then combine), refine (update a draft chunk by chunk) or retrieval. Chunk on natural boundaries.
- **Prompt caching:** the provider saves the processed start of the prompt (the prefix) and reuses it when the next call starts with exactly the same text, which is cheaper and faster. Put stable content first and changing content last, since one changed byte breaks the cache from that point on. Check the cache-read token count. Caching is automatic on OpenAI and Gemini; on Claude you turn it on with `cache_control`.
- **Context budgeting:** give each part of the window a fixed token budget. Count tokens before each call. When over budget, cut old tool output first, then old history, then lower-ranked docs. Cap large tool output.

### 03: Retrieval and Memory

- **Retrieval: three ways to get documents in:**
  - **Classic RAG:** search once before the call and put the top chunks in the prompt. Fast, but bad chunks mean a bad answer.
  - **Agentic search:** give the model search tools so it can search, read and search again. Better for hard questions, but slower.
  - **Just-in-time (JIT):** put only references (file paths, ids) in the context and let the model open what it needs. This is how coding agents work.
- **Retrieval quality checklist:** chunk on structure (200–800 tokens), filter on metadata (date, tenant, access), use hybrid search (keyword + vector), fetch 20 and rerank to the best 3–5, and add a one-line "where this came from" header to each chunk (contextual chunks).
- **Grounding:** tag each doc with an id and date, tell the model to answer only from the docs and cite ids, prefer the newest doc when sources conflict, and say "not found" instead of guessing.
- **Memory systems:** memory is what your system writes down and loads back later; the model itself remembers nothing.
  - **By lifetime:** working (one task), short-term (one conversation), long-term (across sessions).
  - **By content:** semantic (facts), episodic (past events), procedural (how to behave).
- **LangGraph memory:** a checkpointer holds short-term memory per thread; a store holds long-term memory across threads, namespaced per user. Use Postgres or Redis versions in production.
- **Memory rules:** save only lasting facts (an extraction step after each chat), load only the few relevant memories, date-stamp them and allow overwriting (a wrong memory poisons every future session), and let users see and delete them.
- **Project memory files (CLAUDE.md / AGENTS.md):** files a coding agent loads every session: commands, conventions, gotchas. Every line costs tokens, so write only what the agent can't work out from the code.
- **Context feedback loop:** when a needed detail is missing, the model should ask one short question instead of guessing. In agents, make it an `ask_user` tool or a `"status": "needs_info"` field.

### 04: Multi-Agent Context

- **Why split context across agents:** one agent doing everything fills its window with noise (file reads, searches, dead ends).
  - **Context isolation:** the orchestrator gives each sub-task to a subagent with a fresh window. The subagent does the messy work and returns only a short answer.
  - **Benefits:** the main window stays small, and a subagent's mistakes stay inside it.
  - **Cost:** several times more tokens. Use it only when the work splits into independent parts.
- **Giving subagents clear instructions (the "brief"):** a subagent knows only its brief. A good brief states the goal, what is already known, the scope, the limits, the output format, and when it is done.
- **Sharing patterns:** four ways agents can pass information to each other.
  1. **Return values** (the default): the subagent finishes and sends a short answer back to the orchestrator.
  2. **Shared scratchpad:** agents read and write the same file, such as `plan.md` or `findings.md`.
  3. **Shared store:** agents save to and read from a database or vector store.
  4. **Handoff:** one agent passes the whole conversation to another, for example triage → billing agent.

  Rules for sharing:
  - **Send summaries, not full chats.** Pass the conclusions and key ids, not every message.
  - **Need-to-know only.** Each agent gets only the context and tools its job needs.
  - **Use a fixed format.** Agents return JSON with set fields (`file`, `line`, `reason`), which is easier to combine and check than free text.
  - **Log every handoff,** so you can find which agent passed on bad information.

### 05: Failures, Security, Evaluation

- **Context failure modes:**
  - **Poisoning:** a wrong fact keeps getting reused.
  - **Distraction:** too much context.
  - **Confusion:** irrelevant material, such as too many tools.
  - **Clash:** contradicting sources.
  - **Missing:** the needed fact isn't there, so the model guesses.

  More context ≠ better context.
- **Context security:**
  - **Indirect prompt injection:** anything in the window can steer the model, including hidden instructions in docs, web pages and tool results. Wrap untrusted content in tags and label it as data.
  - **Access control at retrieval:** filter what a user may see *before* it reaches the model, never in the prompt.
  - **Protect your data:** redact PII and secrets, protect your knowledge base and memory stores, keep tenants separate, and connect only MCP servers you trust.
  - **Avoid the "lethal trifecta":** private data + untrusted content + a way to send data out.
- **Context evaluation:** decide whether a wrong answer came from the **context** (wrong data) or the **generation** (right data, bad answer).
  - **Measure each stage separately:** retrieval (recall@k), context relevance, grounding (faithfulness) and answer correctness.
  - **Practices:** log the assembled context, keep a retrieval test set, and test long sessions, not just single turns.

---

## In one minute

1. **The model only knows what's in the window.** Your code decides what that is.
2. **More context ≠ better.** Choose the smallest set of high-value tokens.
3. **Order matters.** Stable first (cacheable), long docs before the question, question last.
4. **Compact history** before it rots; keep ids and numbers exactly as written.
5. **Keep important facts in external state**, not only in the chat.
6. **Retrieve, don't paste.** RAG for fixed knowledge, agentic/JIT search for large or changing sources.
7. **Memory is written on purpose**, loaded selectively, and can be wrong.
8. **Subagents keep context clean**, but only with a good brief.
9. **Access control lives in retrieval**, never in the prompt.
10. **Log and evaluate the context** separately from the answer.

## Skipped on purpose

- **Beginner topics** (explicit/implicit context, role and tone): covered in [prompt-engineering/](../prompt-engineering/).
- **Modus, DataHub, Atlan, PostHog:** data catalogs and product analytics platforms. Useful to know they exist (they can feed metadata or usage data into a context layer), but there's nothing context-engineering-specific to learn in them.
