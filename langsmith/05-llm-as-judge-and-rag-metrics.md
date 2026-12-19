# LangSmith 05: LLM-as-Judge and RAG Metrics

## LLM-as-judge

Second model reads question + answer (sometimes reference or retrieved context) → scores against your rubric.

### Using `openevals` (Verified)

```python
from openevals.llm import create_llm_as_judge
from openevals.prompts import CORRECTNESS_PROMPT

def correctness(inputs: dict, outputs: dict, reference_outputs: dict):
    judge = create_llm_as_judge(
        prompt=CORRECTNESS_PROMPT,
        model="openai:<judge-model>",       # provider:model
        feedback_key="correctness",
    )
    return judge(inputs=inputs, outputs=outputs, reference_outputs=reference_outputs)

client.evaluate(target, data="support-qa-v1", evaluators=[correctness])
```

### Writing your own judge prompt

Good rubric, four parts:

1. **Role and task**: "You grade customer-support answers."
2. **Criteria**: concrete, checkable.
3. **Scale**: describe each value. Prefer pass/fail or 1 to 3; 1 to 10 is noisy.
4. **Output format**: reasoning first, then score, as structured output.

```text
You are grading a support answer for FAITHFULNESS.

CONTEXT (retrieved documents):
{context}

ANSWER:
{answer}

An answer is faithful if every factual claim in it is supported by the
CONTEXT. Ignore tone and style.

Think step by step: list each claim, then say whether the context supports it.
Then output:
score: 1 if all claims are supported, otherwise 0
```

### Limits of LLM judges

| Problem | What to do |
| --- | --- |
| Judge disagrees with humans | Label 30 to 50 examples yourself, measure agreement; fix rubric until high |
| Scores drift between runs | Temperature 0, pass/fail scale, reasoning before score |
| Judge prefers long or confident answers | Rubric: length and tone don't count |
| Self-preference | Judge from a different model family than the app |
| Cost | Cheaper judge for simple criteria; sample in production |
| Judge fooled by injected text | Answer = data: wrap in tags, tell judge to ignore instructions inside |

Rule: **a judge not checked against human labels is an opinion, not a metric.**

## RAG metrics

RAG has two parts that fail separately → measure both.

### Retrieval metrics (code, no judge needed)

Needs the correct document id for each question in the dataset.

| Metric | Question it answers |
| --- | --- |
| Hit rate @k | Right document in top k? |
| Recall @k | Share of all relevant documents in top k? |
| Precision @k | Share of top k that are relevant? |
| MRR | How high is the first relevant document? |

```python
def hit_rate_at_5(outputs: dict, reference_outputs: dict) -> bool:
    return reference_outputs["doc_id"] in outputs["retrieved_ids"][:5]

def mrr(outputs: dict, reference_outputs: dict) -> float:
    ids = outputs["retrieved_ids"]
    target = reference_outputs["doc_id"]
    return 1 / (ids.index(target) + 1) if target in ids else 0.0
```

### Generation metrics (usually a judge)

| Metric | Compares | Catches |
| --- | --- | --- |
| Faithfulness (groundedness) | Answer vs retrieved context | Hallucination |
| Answer relevance | Answer vs question | Off-topic answers |
| Correctness | Answer vs reference answer | Wrong answers |
| Context relevance | Retrieved context vs question | Noisy retrieval |

`openevals` ships prompts for several (From memory):

- `RAG_GROUNDEDNESS_PROMPT`
- `RAG_HELPFULNESS_PROMPT`
- `RAG_RETRIEVAL_RELEVANCE_PROMPT`

Current list → `openevals` README. **Ragas** also provides these; wrappable as LangSmith evaluators.

### Diagnosing with the two halves

| Retrieval | Generation | Meaning | Fix |
| --- | --- | --- | --- |
| Good | Good | Working | Nothing |
| Good | Bad | Model ignores or misreads context | Prompt, model, context formatting |
| Bad | Bad | Never had the facts | Chunking, embeddings, hybrid search, reranker |
| Bad | Good | Answered from model memory | Risky; add "answer only from context" |

## Exercise

1. Add `doc_id` to every example.
2. Implement `hit_rate_at_5` and `mrr`.
3. Write a pass/fail faithfulness judge.
4. Hand-label 30 answers; compute judge agreement.
5. Improve rubric until agreement > 85%.
