# LangSmith 02: Tracing

Tracing answers: "what did my app do for this request?"

## Three ways to trace

### 1. LangChain and LangGraph: no code change (Verified)

Set `LANGSMITH_TRACING=true` and `LANGSMITH_API_KEY` → auto-traced:

- chains
- graph nodes
- model calls
- retriever calls
- tool calls

### 2. Wrap the provider SDK (Verified)

```python
from openai import OpenAI
from langsmith.wrappers import wrap_openai

client = wrap_openai(OpenAI())   # every call through this client is logged
```

Also: `wrap_anthropic`, `wrap_gemini`.

### 3. The `@traceable` decorator (Verified)

```python
from langsmith import traceable

@traceable(run_type="tool")          # shows as a tool span
def search_orders(customer_id: str) -> list[dict]:
    ...

@traceable(run_type="retriever")
def retrieve(query: str) -> list[str]:
    ...

@traceable                           # the whole pipeline is one trace
def assistant(question: str) -> str:
    docs = retrieve(question)
    ...
```

Decorated function inside another → **child run**; trace tree mirrors call tree.

## Run types

`llm`, `chain`, `tool`, `retriever`, `embedding`, `prompt`, `parser`. Type sets **UI rendering** (retriever → documents, llm → tokens).

## Metadata, tags and names (Verified for LangChain)

Pass in config at call time; **child runs inherit**.

```python
graph.invoke(
    {"messages": [("user", "Where is my order?")]},
    config={
        "run_name": "support-agent",
        "tags": ["whatsapp", "prod"],
        "metadata": {"tenant_id": "t_123", "app_version": "1.4.2"},
    },
)
```

Metadata = anything you'll **filter by**:

- tenant
- channel
- model
- prompt version
- app version

With `@traceable` (From memory):

```python
@traceable(name="support-agent", tags=["prod"], metadata={"app_version": "1.4.2"})
def assistant(question: str) -> str: ...
```

## Trace only some calls (Verified)

```python
import langsmith as ls

with ls.tracing_context(enabled=True):
    chain.invoke({"question": "..."})      # traced even if the env var is unset

with ls.tracing_context(enabled=False):
    chain.invoke({"question": "..."})      # never traced
```

Use to keep **sensitive requests** out of LangSmith.

## Threads: grouping a conversation (From memory)

Same id in metadata (`session_id`, `thread_id` or `conversation_id`) on every trace of a conversation → grouped in **Threads** view.

## What to look at in a trace

1. **Inputs/outputs per step** → where did wrong text first appear?
2. **Retrieved documents** → was the answer there at all?
3. **Tool calls** → right tool, right arguments?
4. **Latency per step** → which is slow?
5. **Tokens and cost per step** → which is expensive?

## Privacy

Traces contain user messages. Before production traffic:

- **Mask personal data**: hide inputs/outputs or custom masking functions (From memory: `LANGSMITH_HIDE_INPUTS`, `LANGSMITH_HIDE_OUTPUTS`, anonymizer on the `Client`). Confirm in docs: "mask inputs and outputs".
- **Data region** (US or EU) → check against customers' needs.

## Sampling

High volume → trace a fraction. From memory: `LANGSMITH_TRACING_SAMPLING_RATE=0.1` → 10%. Confirm.

## Exercise

1. Tracing on for your LangGraph agent, dev project.
2. Add `tenant_id`, `channel`, `app_version` metadata.
3. Send 20 test conversations.
4. Write down slowest and most expensive step.
