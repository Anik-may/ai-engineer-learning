# Langfuse 04: Prompt Management

Prompts in Langfuse, not code →

- **change without a deploy**
- **every trace records** its prompt version
- **compare** quality, cost, latency per version

## Create a prompt (Verified)

Text prompt:

```python
from langfuse import get_client
langfuse = get_client()

langfuse.create_prompt(
    name="movie-critic",
    type="text",
    prompt="As a {{criticlevel}} movie critic, do you like {{movie}}?",
    labels=["production"],      # optional: promote immediately
)
```

Chat prompt:

```python
langfuse.create_prompt(
    name="support-system",
    type="chat",
    prompt=[
        {"role": "system", "content": "You are a support agent for {{company}}."},
        {"role": "user", "content": "{{question}}"},
    ],
    labels=["production"],
)
```

**Variables**: `{{double curly braces}}`. **Existing name** → new version.

## Fetch and compile (Verified)

```python
prompt = langfuse.get_prompt("movie-critic")            # production version
text = prompt.compile(criticlevel="expert", movie="Dune 2")

chat_prompt = langfuse.get_prompt("support-system", type="chat")
messages = chat_prompt.compile(company="Omnichan", question="Where is my order?")
```

## Versions and labels

- Every save → numbered **version**: 1, 2, 3.
- **Label** → named pointer to a version. `production` = `get_prompt` default; `latest` = newest.
- **Custom labels**: e.g. `staging`, `experiment-a`.

Fetch a specific one (From memory; REST API takes `?label=` / `?version=`, Python SDK matching kwargs):

```python
langfuse.get_prompt("support-system", label="staging")
langfuse.get_prompt("support-system", version=3)
```

**Promote** = move label in UI. **Roll back** = move it back. No deploy.

## Caching (Verified)

SDK caches prompts **in memory**:

- after first fetch → no added latency
- Langfuse unreachable → app keeps cached prompt

From memory: settable TTL (`cache_ttl_seconds`); `fallback` prompt for when the first fetch fails.

## Link a prompt to its traces (From memory)

Pass the prompt object when creating the generation → trace records the version:

```python
with langfuse.start_as_current_observation(
    as_type="generation", name="answer", model="<model>", prompt=prompt
) as gen:
    ...
```

Prompt page then shows **per-version metrics**: latency, cost, scores. Confirm in docs page "Link prompts to traces".

## Config on a prompt (From memory)

Prompt can carry a **`config`** object:

- model name
- temperature
- tool definitions

Read from prompt → change model without a deploy too.

## A safe release workflow

1. **Edit** in UI → version N+1, no label.
2. **Experiment**: run dataset against N+1 (label `staging`).
3. **Compare** scores with `production`.
4. **Better** → move `production` label to N+1.
5. **Watch** online scores for an hour. Worse → move label back.

## Playground

UI playground:

- runs a prompt against a model, variables filled in
- opens a generation from a real trace → replay a failure, edit prompt until it passes

## Exercise

1. Move your agent's system prompt into Langfuse as a chat prompt.
2. Fetch it at runtime with `get_prompt` and compile variables.
3. Create a second version, label it `staging`, and run both over your dataset.
4. Promote the better one and roll back once to practise.
