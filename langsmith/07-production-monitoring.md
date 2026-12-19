# LangSmith 07: Production Monitoring, Feedback and Prompts

Mostly **From memory**. Concepts stable; confirm method names and UI locations in docs before use.

## What to watch in production

| Signal | Why |
| --- | --- |
| Trace volume | Traffic; is tracing working |
| Error rate | Failed model calls, tool errors, timeouts |
| Latency p50 / p95 / p99 | User experience; p95 matters more than average |
| Time to first token | Perceived speed for streamed replies |
| Tokens and cost per trace | Budget; catches runaway loops |
| Feedback scores | Real quality as users see it |
| Tool-call failure rate | Agent reliability |

**Built-in dashboards** per project + **custom charts** grouped by metadata (e.g. cost per tenant, latency per model).

## User feedback

Attach a score to the run that produced the answer.

```python
from langsmith import Client
client = Client()

client.create_feedback(
    run_id=run_id,              # id of the root run for that answer
    key="user_thumb",
    score=1,                    # 1 = up, 0 = down
    comment="Solved my problem",
)
```

Getting `run_id`: generate it, pass in config at invoke (Verified: custom root `run_id` = trace id), store with the chat message → thumbs button sends it back.

```python
import uuid
run_id = uuid.uuid4()
graph.invoke(inputs, config={"run_id": run_id})
```

## Online evaluation

Evaluators run **automatically on production traces**, no reference answer.

- **Configure** in UI on a tracing project: filter (e.g. root runs tagged `prod`), sampling rate, LLM-judge or code evaluator.
- **Scores** → attached to traces as feedback.
- **Good checks**:
  - faithfulness to retrieved context
  - answer relevance
  - toxicity
  - "did the bot refuse correctly"
  - language matches the user's
- **Sample** (e.g. 5% to 10%) → control cost.

## Automation rules

Rules act on traces matching a filter:

- add to a dataset (e.g. all thumbs-down traces)
- add to an annotation queue for human review
- run an online evaluator
- trigger a webhook

Useful loop: thumbs-down trace → annotation queue → human writes correct answer → example in regression dataset.

## Annotation queues

Review inbox: reviewer sees trace → scores against rubric → can edit output into a reference answer. Use to **build datasets** and **check judge-human agreement**.

## Alerts

On error rate, latency, or feedback score drop → via webhook or pager integration.

## Prompt management

Prompts in LangSmith, not code → **change without deploy**; every trace records its **prompt version**.

```python
from langsmith import Client
client = Client()

prompt = client.pull_prompt("support-system-prompt")          # latest
prompt = client.pull_prompt("support-system-prompt:prod")     # a tagged version
client.push_prompt("support-system-prompt", object=my_prompt_template)
```

- **Each save = commit**; tags (`prod`, `staging`) point at commits.
- **Playground**: run prompt against a dataset, compare versions side by side before promoting.

## Production checklist

1. Separate projects: dev, staging, production.
2. `tenant_id`, `channel`, `app_version`, `prompt_version` in metadata.
3. Personal data masked before leaving your servers.
4. Sampling if volume high.
5. Thumbs up/down wired to `create_feedback`.
6. One online faithfulness evaluator on a sample.
7. Rule: thumbs-down → annotation queue.
8. Alert on error rate and p95 latency.
9. **Tracing failures must never break the request**: traces send in background, but wrap your own feedback calls in try/except.

## Exercise

1. Thumbs up/down in chat widget → feedback to LangSmith.
2. Online faithfulness evaluator on 10% of production-tagged traces.
3. Rule: thumbs-down traces → annotation queue.
4. Review 20; add corrected ones to regression dataset.
