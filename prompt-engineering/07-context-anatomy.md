# Prompt Engineering 07: Anatomy of Context

Roadmap nodes:

- **Context Eng. Basics**
- **Anatomy of Context**
- **Context Sources**
- **Context Failure Modes**
- **What is a Context Layer?**

## From prompt to context

Prompt engineering: *"how do I word this?"* Context engineering: *"what should be in the window at this step?"* In agents and long conversations, most of the window isn't your hand-written prompt but:

- history
- tool results
- retrieved documents

Getting **that** right beats wording.

## What fills the context window

```
┌──────────────────────────────────────────┐
│ System prompt (rules, identity)          │  stable
│ Tool definitions                         │  stable
│ Memory / project notes (CLAUDE.md, etc.) │  semi-stable
│ Retrieved documents (RAG, search)        │  per request
│ Conversation history                     │  grows each turn
│ Tool calls + tool results                │  grows fast in agents
│ Current user message                     │  per request
│ ─ space reserved for the model's reply ─ │
└──────────────────────────────────────────┘
```

Every block competes for the same tokens; every token costs money and latency.

## Context sources

| Source | Reliability | Freshness | Cost | Notes |
| --- | --- | --- | --- | --- |
| User input | Varies, untrusted | Live | Low | Validate; may contain injections |
| Internal docs / KB | High | Can be stale | Retrieval cost | Needs re-indexing |
| Databases / APIs | High | Live | Call latency | Only needed fields |
| Tool results | Medium | Live | Can be huge | Summarise or trim |
| Web search | Low to medium | Live | Medium | Untrusted; cite sources |
| Conversation history | Medium | Session | Grows linearly | Compact over time |
| Long-term memory | Medium | Can be stale | Low | Can store wrong "facts" |

Per source, ask:

- **Is it needed?**
- **Is it trusted?**
- **Is it current?**
- **How many tokens is it worth?**

## Context failure modes

| Failure | What happens | Example | Fix |
| --- | --- | --- | --- |
| **Poisoning** | Wrong fact enters context and keeps being reused | Agent hallucinates a file path and keeps referring to it | Validate tool outputs, model re-checks, fresh context |
| **Distraction** | Too much context → model loses focus | 100k-token history, model repeats old actions | Compaction, summaries, trimming |
| **Confusion** | Irrelevant material misleads the model | 40 tools loaded, wrong one called | Load fewer tools, retrieve only relevant docs |
| **Clash** | Parts of context contradict | Old and new policy docs both retrieved | Deduplicate, version and date-stamp sources, precedence rules |

Rule: **more context ≠ better context.** Quality drops as the window fills with low-value tokens ("context rot", file 09).

## What is a context layer?

The system part between data and model. Decides **what goes into the window for each call**.

```
Data sources ──► [ Context layer ] ──► Model
(docs, DBs,       - retrieve           (sees only what
 APIs, memory)    - filter & rank       the layer chose)
                  - summarise / compact
                  - format & order
                  - enforce token budget
                  - apply access control
```

Build it (retrieval pipeline, memory store, assembly code) or use a platform. Either way, **real software**:

- log what was included on every call
- test it
- evaluate separately from the prompt (file 10)

## Assembly example

```python
from langchain_core.messages import SystemMessage, HumanMessage, trim_messages

def build_context(user_msg, user):
    # Retrieval: top 5 chunks for this tenant, with relevance scores (0 to 1)
    hits = vector_store.similarity_search_with_relevance_scores(
        user_msg, k=5, filter={"tenant": user.tenant})
    docs = [doc for doc, score in hits if score > 0.7]       # drop weak hits

    # History: keep only the most recent 2,000 tokens of the conversation
    history = trim_messages(get_history(user.session), max_tokens=2000,
                            strategy="last", token_counter=model)
    memory = get_memory(user.id, relevant_to=user_msg, limit=5)

    return [
        SystemMessage(SYSTEM_PROMPT),
        *history,
        HumanMessage(f"""
<memory>{fmt(memory)}</memory>
<documents>{fmt_docs(docs)}</documents>
<question>{user_msg}</question>
Answer from the documents. Cite doc ids. Say if the answer is not there."""),
    ]

reply = model.invoke(build_context(user_msg, user))
```

`vector_store` is any LangChain vector store (Chroma, PGVector, Pinecone and so on). `get_history`, `get_memory`, `fmt` and `fmt_docs` stand for your own code. History goes in as real chat messages instead of text inside the prompt, so the model sees who said what.
