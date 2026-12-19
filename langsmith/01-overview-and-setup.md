# LangSmith 01: Overview and Setup

## What LangSmith is

Hosted platform from the LangChain team for three jobs:

1. **Observability**: every step of an LLM app recorded as a trace.
2. **Evaluation**: run app over a dataset, score results.
3. **Prompt engineering**: version, test, compare prompts.

Works with **any code**, not only LangChain. With LangChain/LangGraph → tracing via env vars, no code change.

## Core vocabulary

| Term | Meaning |
| --- | --- |
| Run | One unit of work: an LLM call, a tool call, a retriever call, a chain |
| Trace | Tree of runs for one request, first input to final output |
| Project | Named bucket traces are written to |
| Thread | Several traces grouped as one conversation |
| Dataset | Collection of examples for testing |
| Example | One test case: inputs + optional reference outputs |
| Experiment | One run of app over a dataset, with scores |
| Evaluator | Function that scores an output |
| Feedback | Score on a run (human, code, or LLM judge) |

## Setup (Verified)

```bash
pip install -U langsmith openevals
```

Create an API key in the UI under **Settings**, then:

```bash
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY="<your-langsmith-api-key>"
export LANGSMITH_PROJECT="omnichan-dev"        # which project receives traces
# Only if your account is outside the US region:
export LANGSMITH_ENDPOINT="https://eu.api.smith.langchain.com"
```

Notes:

- **Agent-organised workspaces**: docs also describe `LANGSMITH_AGENT_ID` and `LANGSMITH_AGENT_ENVIRONMENT` (`local`, `development`, `staging`, `production`); with those, remove `LANGSMITH_PROJECT`. Check which style your workspace uses.
- **Old names**: `LANGCHAIN_TRACING_V2`, `LANGCHAIN_API_KEY` → prefer `LANGSMITH_*`.
- **Never commit the key** → keep in `.env`, add `.env` to `.gitignore`.

## First trace in five lines (Verified)

```python
from langsmith import traceable

@traceable
def answer(question: str) -> str:
    return "42"

answer("What is the meaning of life?")
```

Open the project in the UI → one trace.

## Pricing

**Free tier** with monthly trace limit; paid plans above. Numbers not verified; check https://www.langchain.com/pricing.

## What to learn next

1. `02-tracing.md` → see inside your agent.
2. `03-datasets.md`, `04-evaluation.md` → measure quality.
3. `07-production-monitoring.md` → watch a live system.
