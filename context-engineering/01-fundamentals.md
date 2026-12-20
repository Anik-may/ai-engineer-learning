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

The model is **stateless**. Every call starts from zero, and it knows only its training plus what is in this window:

```text
┌──────────────────────────────────────────┐
│ System prompt (rules, identity)          │  stable
│ Tool definitions                         │  stable
│ Memory / project notes                   │  semi-stable
│ Retrieved documents                      │  per request
│ Conversation history                     │  grows every turn
│ Tool calls + tool results                │  grows fast in agents
│ Current user message                     │  per request
│ ── space reserved for the reply ──       │
└──────────────────────────────────────────┘
```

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

## MCP (Model Context Protocol)

MCP is an open standard for plugging context sources into AI apps. A service is wrapped once as an **MCP server**; any **MCP client** (Claude apps, IDEs, agent frameworks) can connect to it.

A server offers three things, which differ in **who decides to load them**:

| Primitive | What | Who triggers it | Example |
| --- | --- | --- | --- |
| **Tools** | Functions with a schema | The model | `search_issues(query)` |
| **Resources** | Read-only data by URI | Your app | a file, a DB schema |
| **Prompts** | Reusable templates | The user | a `/review-pr` command |

Context engineering view: MCP makes adding sources easy, which makes **overloading** the window easy too. Every connected server's tool definitions cost tokens on every call, and its results are text you didn't write (see file 05, security). Connect only what the task needs.

Full details: [mcp/](../mcp/) folder in this repo.
