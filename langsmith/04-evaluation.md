# LangSmith 04: Evaluation

Evaluation = run app over dataset + score every output + compare runs.

## The three parts

1. **Target**: function under test; `inputs` → `outputs`.
2. **Dataset**: the examples (`03-datasets.md`).
3. **Evaluators**: functions returning a score.

## Minimal working evaluation (Verified)

```python
from langsmith import Client

client = Client()

def target(inputs: dict) -> dict:
    answer = my_agent(inputs["question"])       # your app
    return {"answer": answer}

def exact_match(outputs: dict, reference_outputs: dict) -> bool:
    return outputs["answer"].strip() == reference_outputs["answer"].strip()

results = client.evaluate(
    target,
    data="support-qa-v1",
    evaluators=[exact_match],
    experiment_prefix="baseline",
    max_concurrency=4,
)
```

Prints a link to the experiment in the UI.

## Writing evaluators (Verified)

Takes any subset of these arguments, by name:

- `inputs: dict` example inputs
- `outputs: dict` target's return
- `reference_outputs: dict` example's reference outputs
- `run` full run object (intermediate steps)
- `example` full example object

Allowed return values:

| Return | Treated as |
| --- | --- |
| `bool`, `int`, `float` | Numeric metric named after the function |
| `str` | Categorical metric |
| `dict` with `key` and `score` (or `value`) | Named metric; `comment` explains |
| `list[dict]` | Several metrics from one function |

Examples:

```python
def is_concise(outputs: dict) -> bool:
    return len(outputs["answer"]) < 600

def cites_source(outputs: dict) -> dict:
    ok = "[source:" in outputs["answer"]
    return {"key": "cites_source", "score": int(ok),
            "comment": "" if ok else "No citation marker found"}

def retrieval_hit(outputs: dict, reference_outputs: dict) -> bool:
    # your target must return the retrieved doc ids
    return reference_outputs["doc_id"] in outputs["retrieved_ids"]
```

Async apps → async evaluators and `aevaluate()`.

## Kinds of evaluator

| Kind | Example | Cost | Trust |
| --- | --- | --- | --- |
| Code / heuristic | exact match, regex, JSON valid, length | Free | High |
| Reference-based | answer matches the gold answer | Low | High |
| LLM-as-judge | faithfulness, tone, relevance | Model calls | Medium; needs checking |
| Human | annotation queue | Time | Highest |
| Pairwise | which of two answers is better | Model calls | Good for small differences |

**Code evaluators wherever possible**; judge only for what code can't measure. See `05-llm-as-judge-and-rag-metrics.md`.

## Comparing experiments

Same dataset, two `experiment_prefix` values (e.g. `baseline`, `new-prompt`) → select both in UI → **comparison view**: per-example differences and regressions.

Workflow:

1. Run `baseline`. Record scores.
2. Change **one thing** (prompt, model, chunk size).
3. Run again. Compare.
4. Keep only if scores rise and nothing important regresses.

## Summary evaluators (From memory)

Scores the **whole experiment**, not one example (precision, recall, F1). Pass via `summary_evaluators=[...]`; receives lists of outputs and reference outputs. Confirm signature in docs: "summary evaluator".

## Evaluating agents

Three levels, cheapest → most detailed:

1. **Final answer**: last message correct?
2. **Trajectory**: right tools, sensible order? Target returns tool-name list → compare with expected.
3. **Single step**: given this state, right next tool?

```python
def right_tools(outputs: dict, reference_outputs: dict) -> bool:
    return outputs["tools_called"] == reference_outputs["expected_tools"]
```

## Repetitions and noise

LLM outputs vary → for important comparisons, run each example several times (From memory: `num_repetitions=3`); compare **averages**, not single runs.

## Exercise

1. Write `target` for your agent.
2. Add three code evaluators: `retrieval_hit`, `is_concise`, `right_tools`.
3. Run a `baseline` experiment.
4. Change system prompt, run `prompt-v2`, compare in UI.
5. Note which examples regressed and why.
