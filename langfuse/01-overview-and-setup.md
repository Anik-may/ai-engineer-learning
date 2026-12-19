# Langfuse 01: Overview and Setup

## What Langfuse is

Open-source LLM engineering platform. Same ground as LangSmith:

1. **Observability**: traces of every model call, tool call, retrieval.
2. **Prompt management**: versioned prompts fetched at runtime.
3. **Evaluation**: datasets, experiments, scores, LLM-as-judge, human review.

Differences:

- **Open source**, **self-hostable** (`06-self-hosting.md`).
- **Framework-neutral**, built on **OpenTelemetry**.
- Hosted **cloud** version too.

## Data model

| Term | Meaning | LangSmith equivalent |
| --- | --- | --- |
| Trace | One request end to end | Trace |
| Observation | One step inside a trace | Run |
| Span | Observation for a generic step | Chain run |
| Generation | Observation for a model call, with model, tokens, cost | LLM run |
| Session | Traces grouped into a conversation | Thread |
| User | The end user a trace belongs to | Metadata |
| Score | A number, category or boolean on a trace or observation | Feedback |
| Dataset / item | Test collection / one test case | Dataset / example |
| Dataset run / experiment | One execution over a dataset | Experiment |
| Prompt | Versioned prompt with labels | Prompt commit and tag |

## Versions (Verified)

- **Python SDK: v5**. LangChain integration needs `langchain-core>=1`.
- **Self-hosted server: v4** (SDK v5 needs server v4.59.0+).

**SDK v2 tutorials** use a different API (`langfuse.trace(...)`, `langfuse.decorators`). Don't copy them.

## Setup (Verified)

```bash
pip install langfuse
```

Create a project in the UI, copy keys into `.env`:

```bash
LANGFUSE_SECRET_KEY="sk-lf-..."
LANGFUSE_PUBLIC_KEY="pk-lf-..."
LANGFUSE_BASE_URL="https://cloud.langfuse.com"     # or your self-hosted URL
```

**Self-hosting** → `LANGFUSE_BASE_URL` is your own address, e.g. `http://localhost:3000`.

## First trace (Verified)

```python
from langfuse import get_client, observe

langfuse = get_client()

@observe
def answer(question: str) -> str:
    return "42"

answer("What is the meaning of life?")
langfuse.flush()        # send buffered data before the script exits
```

**`flush()`** needed in:

- short scripts
- tests
- serverless functions

Long-running servers send in the background.

## What to learn next

1. `02-tracing.md`, `03-langchain-langgraph.md` → instrument your agent.
2. `04-prompt-management.md`.
3. `05-datasets-experiments-scores.md` → evaluate.
4. `06-self-hosting.md` → if data must stay on your servers.
