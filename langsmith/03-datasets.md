# LangSmith 03: Datasets

Dataset = your test suite. Evaluation is only as good as the dataset.

## What an example looks like

```python
{
    "inputs": {"question": "How do I reset my password?"},
    "outputs": {"answer": "Go to Settings > Security > Reset password."},  # reference
    "metadata": {"category": "account", "language": "en", "source": "prod-trace"},
}
```

- `inputs`: what the app receives.
- `outputs`: reference ("gold") answer. Optional, strongly recommended.
- `metadata`: labels for slicing results.

## Create a dataset in code (Verified)

```python
from langsmith import Client

client = Client()

dataset = client.create_dataset(
    dataset_name="support-qa-v1",
    description="Customer support questions with reference answers.",
)

examples = [
    {
        "inputs": {"question": "How do I reset my password?"},
        "outputs": {"answer": "Go to Settings > Security > Reset password."},
        "metadata": {"category": "account"},
    },
    {
        "inputs": {"question": "আমার অর্ডার কোথায়?"},
        "outputs": {"answer": "অর্ডার নম্বর দিন, আমি ট্র্যাকিং দেখে জানাচ্ছি।"},
        "metadata": {"category": "orders", "language": "bn"},
    },
]

client.create_examples(dataset_id=dataset.id, examples=examples)
```

## Read, filter, update (Verified)

```python
examples = client.list_examples(dataset_name="support-qa-v1")
account_only = client.list_examples(
    dataset_name="support-qa-v1", metadata={"category": "account"}
)

client.update_example(
    example_id=example.id,
    outputs={"answer": "Updated reference answer."},
    split="test",
)
```

## Splits (Verified)

Tag examples with a split (`train`, `test`, `regression`) → run experiment on one split. Common setup:

- `smoke`: 10 examples, every commit.
- `regression`: fixed bugs; must never fail again.
- `full`: everything, before release.

## Where examples come from

| Source | How | Good for |
| --- | --- | --- |
| Hand-written | You write Q and A | Core behaviour, edge cases |
| Production traces | "Add to dataset" in UI, or query runs in code | Realistic inputs |
| Failures | Every bug report → example | Regression protection |
| Synthetic | LLM generates questions from your docs | Cheap coverage |
| Adversarial | Prompt injections, off-topic, abusive input | Security testing |

Building from traces in code (Verified in outline; check exact call):

```python
runs = client.list_runs(project_name="omnichan-prod", is_root=True, limit=50)
examples = [{"inputs": r.inputs, "outputs": r.outputs} for r in runs]
client.create_examples(dataset_id=dataset.id, examples=examples)
```

**Review outputs** before using as references: production answer ≠ correct answer.

## Rules for a good dataset

1. **Start small** → 30 good examples beat 500 careless ones.
2. **Cover categories evenly**; record category in metadata.
3. **Hard cases**:
   - ambiguous questions
   - missing information
   - questions the bot must refuse
   - mixed Bangla and English
4. **Negatives**: answer not in documents → correct output "I don't know".
5. **Version it**: name `-v1`, `-v2`. LangSmith also versions on every change → past experiments reproducible.
6. **Keep growing**: add every production failure.

## Dataset types (From memory)

- **Key-value**: free-form dict inputs/outputs (default). Right for agents and RAG.
- **Chat**: lists of messages.
- **LLM**: single prompt and completion.

## Exercise

Build `support-qa-v1`, 50 examples: 30 normal, 10 hard, 5 unanswerable, 5 adversarial. `category` and `language` in metadata.
