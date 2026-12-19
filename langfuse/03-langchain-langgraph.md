# Langfuse 03: LangChain and LangGraph Integration

Unlike LangSmith, env vars alone don't trace LangChain → pass a **callback handler**.

## The callback handler (Verified)

```python
from langfuse.langchain import CallbackHandler

langfuse_handler = CallbackHandler()

agent.invoke(
    {"messages": [{"role": "user", "content": "what is 42 + 58?"}]},
    config={"callbacks": [langfuse_handler]},
)
```

Same pattern for:

- chains
- LangGraph graphs
- agents

Every **node, model call, tool call** → an observation.

**Requires**: Python SDK v5, `langchain-core>=1`.

## User, session and tags (Verified)

**Option A**: LangChain metadata:

```python
config = {
    "callbacks": [langfuse_handler],
    "metadata": {
        "langfuse_user_id": "user_123",
        "langfuse_session_id": "conv_abc",
        "langfuse_tags": ["whatsapp", "prod"],
    },
}
graph.invoke(inputs, config=config)
```

**Option B**: SDK:

```python
from langfuse import propagate_attributes

with propagate_attributes(
    trace_name="support-agent",
    session_id="conv_abc",
    user_id="user_123",
):
    graph.invoke(inputs, config={"callbacks": [langfuse_handler]})
```

## Streaming

Same config to `stream` / `astream`. Trace completes when the stream ends.

```python
async for chunk in graph.astream(inputs, config={"callbacks": [langfuse_handler]}):
    ...
```

## FastAPI pattern

**One handler** at startup, reused; **per-request attributes** around the call.

```python
from fastapi import FastAPI
from langfuse import get_client, propagate_attributes
from langfuse.langchain import CallbackHandler

app = FastAPI()
langfuse = get_client()
handler = CallbackHandler()

@app.post("/chat")
async def chat(req: ChatRequest):
    with propagate_attributes(
        user_id=req.user_id,
        session_id=req.conversation_id,
        metadata={"tenant_id": req.tenant_id, "channel": req.channel},
    ):
        result = await graph.ainvoke(
            {"messages": req.messages},
            config={"callbacks": [handler]},
        )
    return result
```

**Shutdown** → `langfuse.flush()` (From memory: or `langfuse.shutdown()`).

## Mixing decorators and the handler

Plain Python + LangChain → **`@observe`** on the outer function, **handler** on the inner LangChain call. LangChain observations nest under the decorated span.

## Using a Langfuse prompt in LangChain (From memory)

```python
from langchain_core.prompts import ChatPromptTemplate

lf_prompt = langfuse.get_prompt("support-system", type="chat")
prompt = ChatPromptTemplate.from_messages(
    lf_prompt.get_langchain_prompt(),
    # attaching the prompt to metadata links generations to this version
)
prompt.metadata = {"langfuse_prompt": lf_prompt}
```

Confirm linking in docs page "Link prompts to traces".

## Running LangSmith and Langfuse together

**No conflict**: LangSmith via env vars, Langfuse via callback. Useful for comparing. **In production**, turn one off → avoid double overhead.

## Exercise

1. Add `CallbackHandler` to your LangGraph agent.
2. Pass user id, session id and tenant id.
3. Trigger a tool error on purpose and find it in the trace.
4. Compare the same request in LangSmith and Langfuse. Note what each shows that the other doesn't.
