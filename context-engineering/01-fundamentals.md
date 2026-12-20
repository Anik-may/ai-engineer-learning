# Context Engineering 01: Fundamentals

Roadmap nodes: **Context vs Prompt Engineering**, **What is a Context Layer?**, **Context Sources**, **MCP**.

## Context vs prompt engineering

| | Prompt engineering | Context engineering |
| --- | --- | --- |
| Question | *"How do I word this?"* | *"What should the model see at this step?"* |
| Works on | The instructions you write | Everything in the window: history, documents, tool results, memory |
| Changes | Rarely (you edit it by hand) | Every call (code builds it) |
| Typical failure | Vague or conflicting instructions | Right prompt, wrong or missing information |

In a chatbot, your prompt is most of the window. In an agent after 20 tool calls, your prompt might be 3% of it. The rest is data your code chose to put there. **Choosing that data well matters more than wording.**

## What fills the context window

The model is **stateless**. Every call starts from zero, and it knows only its training plus what is in this window.

A context window can have up to **7 components**, plus space kept free for the reply:

```text
┌──────────────────────────────────────────────┐
│ 1. System prompt (rules, identity)           │  stable
│ 2. Tool definitions                          │  stable
│ 3. Memory / project notes                    │  semi-stable
│ 4. Retrieved documents                       │  per request
│ 5. Conversation history                      │  grows every turn
│ 6. Tool calls + tool results                 │  grows fast in agents
│ 7. Current user message                      │  per request
│ ── space reserved for the reply ──           │
└──────────────────────────────────────────────┘
```

1. **System prompt:** rules, role and identity ("You are a support agent…").
2. **Tool definitions:** descriptions of the tools the model can call.
3. **Memory / project notes:** saved facts about the user or project (e.g. `CLAUDE.md`).
4. **Retrieved documents:** chunks fetched for this question (RAG).
5. **Conversation history:** earlier user and assistant messages.
6. **Tool calls + tool results:** what the model called and what came back.
7. **Current user message:** the new question.

Not every app uses all 7. A simple chatbot may have only 1, 5 and 7; an agent usually has all of them. The numbering is also the recommended order: stable parts first (good for caching), the question last.

All blocks share one token budget. Every token costs money, adds latency, and competes for the model's attention.

## What is a context layer?

The model can't read your databases or documents directly. It only sees the text you send it on each call.

The **context layer** is the code between your data and the model. Before every call it picks the useful pieces, trims and orders them, and puts them into the prompt. In short: it decides **what the model gets to see this time**.

```text
┌─────────────────────────────────────────┐
│               DATA SOURCES              │
│                                         │
│  documents · databases · APIs · memory  │
└────────────────────┬────────────────────┘
                     ▼
┌─────────────────────────────────────────┐
│              CONTEXT LAYER              │
│                                         │
│   1. retrieve                           │
│   2. filter & rank                      │
│   3. summarise / compact                │
│   4. format & order                     │
│   5. enforce token budget               │
│   6. apply access control               │
└────────────────────┬────────────────────┘
                     ▼
┌─────────────────────────────────────────┐
│                  MODEL                  │
│                                         │
│   sees ONLY what the layer chose        │
└─────────────────────────────────────────┘
```

Treat it as real software: **log** exactly what went into the window on every call, and **test** that the right pieces get picked.

> Example: a user asks *"What is the refund policy?"* and gets a wrong answer. The log shows the context layer sent the **shipping policy**. The prompt was fine; the data was wrong. Without the log you would have "fixed" the prompt.

### Assembly example

```python
from langchain_core.messages import SystemMessage, HumanMessage, trim_messages
from langchain.chat_models import init_chat_model

model = init_chat_model("anthropic:claude-sonnet-5-5")

def build_context(user_msg, user):
    # 1. Retrieve: top 5 chunks for this tenant only, drop weak matches
    hits = vector_store.similarity_search_with_relevance_scores(
        user_msg, k=5, filter={"tenant": user.tenant})
    docs = [doc for doc, score in hits if score > 0.7]

    # 2. History: keep only the last ~2,000 tokens of the conversation
    history = trim_messages(get_history(user.session), max_tokens=2000,
                            strategy="last", token_counter=model, start_on="human")

    # 3. Memory: a few facts about this user that relate to the question
    memory = get_memory(user.id, query=user_msg, limit=5)

    # 4. Order: stable first, changing last, question at the very end
    return [
        SystemMessage(SYSTEM_PROMPT),
        *history,
        HumanMessage(f"""<memory>{fmt(memory)}</memory>
<documents>{fmt_docs(docs)}</documents>
<question>{user_msg}</question>
Answer from the documents and cite doc ids. If the answer is not there, say so."""),
    ]

messages = build_context(user_msg, user)
log_context(messages)                 # what the model saw, for debugging
reply = model.invoke(messages)
```

`vector_store` is any LangChain vector store (Chroma, PGVector, Pinecone…). `get_history`, `get_memory`, `fmt`, `fmt_docs` and `log_context` are your own code.

## Context sources

| Source | Trust | Freshness | Watch out for |
| --- | --- | --- | --- |
| User input | Untrusted | Live | Injections; validate |
| Internal docs / KB | High | Can be stale | Re-index on change; date-stamp |
| Databases / APIs | High | Live | Send only needed fields |
| Tool results | Medium | Live | Can be huge; trim or summarise |
| Web search | Low–medium | Live | Untrusted; cite sources |
| Conversation history | Medium | Session | Grows every turn; compact |
| Long-term memory | Medium | Can be stale | Wrong "facts" persist across sessions |

For each source ask: **Is it needed? Is it trusted? Is it current? How many tokens is it worth?**

