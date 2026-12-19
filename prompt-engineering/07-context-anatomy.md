# Prompt Engineering 07: Anatomy of Context

Roadmap nodes:

- **Context Eng. Basics**
- **Anatomy of Context**
- **Context Sources**
- **Context Failure Modes**
- **What is a Context Layer?**

## From prompt to context

Prompt engineering asks *"how do I word this?"* Context engineering asks *"what should be in the window at this step?"* In agents and long conversations, most of the window is not your hand-written prompt. It is:

- history
- tool results
- retrieved documents

Getting **that** right matters more than wording.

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

Every block competes for the same tokens, and every token costs money and adds latency.

## Context sources

| Source | Reliability | Freshness | Cost | Notes |
| --- | --- | --- | --- | --- |
| User input | Varies, untrusted | Live | Low | Validate it. It can contain injections |
| Internal docs / KB | High | Can be stale | Retrieval cost | Needs re-indexing |
| Databases / APIs | High | Live | Call latency | Return only the fields you need |
| Tool results | Medium | Live | Can be huge | Summarise or trim them |
| Web search | Low to medium | Live | Medium | Untrusted. Cite the sources |
| Conversation history | Medium | Session | Grows linearly | Compact it over time |
| Long-term memory | Medium | Can be stale | Low | Can store wrong "facts" |

The design questions for each source:

- **Is it needed?**
- **Is it trusted?**
- **Is it current?**
- **How many tokens is it worth?**

## Context failure modes

| Failure | What happens | Example | Fix |
| --- | --- | --- | --- |
| **Poisoning** | A wrong fact enters the context and keeps being reused | Agent hallucinates a file path and keeps referring to it | Validate tool outputs, let the model re-check, start fresh context |
| **Distraction** | Too much context, so the model loses focus on the task | 100k-token history and the model repeats old actions | Compaction, summaries, trimming |
| **Confusion** | Irrelevant material misleads the model | 40 tools loaded, the wrong one gets called | Load fewer tools, retrieve only relevant docs |
| **Clash** | Parts of the context contradict each other | Old policy doc and new policy doc both retrieved | Deduplicate, version and date-stamp sources, set precedence rules |

Rule: **more context is not better context.** Quality usually drops as the window fills with low-value tokens ("context rot", file 09).

## What is a context layer?

The context layer is the part of the system between your data and the model. It decides **what goes into the window for each call**.

```
Data sources ──► [ Context layer ] ──► Model
(docs, DBs,       - retrieve           (sees only what
 APIs, memory)    - filter & rank       the layer chose)
                  - summarise / compact
                  - format & order
                  - enforce token budget
                  - apply access control
```

You can build it yourself (retrieval pipeline, memory store, assembly code) or use a platform. Either way, treat it as **real software**:

- log what was included on every call
- test it
- evaluate it separately from the prompt (file 10)

## Assembly example

```python
def build_context(user_msg, user):
    docs = retrieve(user_msg, k=5, filters={"tenant": user.tenant})
    docs = [d for d in docs if d.score > 0.7]                 # drop weak hits
    history = compact(get_history(user.session), max_tokens=2000)
    memory = get_memory(user.id, relevant_to=user_msg, limit=5)

    return [
        system(SYSTEM_PROMPT),
        user_turn(f"""
<memory>{fmt(memory)}</memory>
<documents>{fmt_docs(docs)}</documents>
<history>{history}</history>
<question>{user_msg}</question>
Answer from the documents. Cite doc ids. Say if the answer is not there.""")
    ]
```
