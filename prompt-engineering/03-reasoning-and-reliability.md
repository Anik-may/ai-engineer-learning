# Prompt Engineering 03: Reasoning Techniques and Reliability

Roadmap nodes:

- **Reasoning Techniques**
- **Chain of Thought (CoT)**
- **Tree of Thoughts (ToT)**
- **Improving Reliability**
- **Self Consistency & Evaluation**

## Why reasoning prompts work

Models produce one token at a time. Answer immediately → all "thinking" happens in that single token. Steps first → each step is context for the next: more computation plus a scratchpad. Helps most with:

- maths
- logic
- multi-step planning
- problems with several constraints

Little help for simple lookups or creative writing.

## Chain of Thought (CoT)

### Zero-shot CoT

Add one instruction:

```
Q: A shop sells pens at 3 for $2. How much do 18 pens cost?
Think step by step, then give the final answer on the last line as "Answer: $X".
```

### Few-shot CoT

Worked examples including the reasoning:

```
Q: Tom has 5 apples, gives away 2, buys 4. How many?
A: Starts with 5. Gives away 2 -> 3. Buys 4 -> 7. Answer: 7

Q: {{question}}
A:
```

### Structured CoT (best for parsing)

```
Work through the problem in <thinking> tags.
Then give only the final result in <answer> tags.
```

Code reads `<answer>`, logs `<thinking>` for debugging.

### CoT and reasoning models

Reasoning models (and "extended thinking" on) already reason internally. With them:

- **No long step-by-step scripts.** High-level "think carefully about edge cases" often beats dictating each step.
- **Depth** → **effort / thinking budget** setting (file 05), not prompt text.
- **Few-shot examples** of *how* to reason still help; don't over-specify steps.

### CoT pitfalls

- **Cost and latency:** more output tokens → more cost, slower.
- **Unfaithful reasoning:** written steps aren't always the real reason. Don't use them as explanation in high-stakes cases.
- **Leaking reasoning to users:** keep it in tags, strip before showing.

## Tree of Thoughts (ToT)

CoT = one line of reasoning. ToT = search algorithm:

- explore **several branches**
- score them
- continue with the best

```
Step 1  Generate 3 different approaches to the problem.
Step 2  For each approach, rate: likely to succeed / maybe / impossible, with reason.
Step 3  Expand the best 1 to 2 approaches one more step.
Step 4  Repeat until solved; backtrack if a branch dead-ends.
```

Possible in one prompt ("imagine three experts each write one step, share it, and drop out if they are wrong"), but real ToT is **code-driven**. Your program:

- calls the model to propose next steps
- calls again to evaluate them
- keeps the frontier of best branches

Use for:

- puzzles
- planning
- design choices where an early wrong step is costly

Expensive; for most tasks CoT + self-consistency is enough.

## Self-consistency

1. Run the same CoT prompt **N times** with temperature > 0 (for example N=5, T=0.7).
2. Extract the final answer from each run.
3. Take the **majority vote**.

```python
answers = [extract_answer(llm(prompt, temperature=0.7)) for _ in range(5)]
final = Counter(answers).most_common(1)[0][0]
agreement = Counter(answers).most_common(1)[0][1] / len(answers)
```

**Agreement rate** = free confidence signal: 5/5 → probably right; 2/5 → flag or escalate.

Only for comparable answers (numbers, labels, short facts). Free text → ask a model to pick the most consistent answer.

## Self-evaluation (self-critique)

Model checks its own output in a second pass:

```
Here is a draft answer in <draft>.
Check it against the question and the sources in <docs>:
1. List any claim not supported by the docs.
2. List any part of the question not answered.
3. Output a corrected answer in <final>.
```

Patterns:

- **Generate → critique → revise** (one or two rounds). Gains flatten quickly.
- **Verification questions:** model writes fact-check questions about its draft, answers them independently, fixes the draft (Chain-of-Verification).
- **Separate call** for critique. Same call → model approves its own work.

## Other reliability tools

| Technique | Idea |
| --- | --- |
| Prompt ensembling | Several *different* prompts (wording or examples), then vote |
| Calibration | Ask for confidence; check on an eval set that "80% confident" = right 80% of the time |
| Least-to-most | Break problem into sub-questions, solve in order |
| Step-back prompting | Ask the general principle first ("what physics law applies?"), then the specific case |
| Debiasing | Balance example labels, shuffle order, tell model not to rely on stereotypes |

## Choosing

```
Simple task                -> no CoT
Multi-step / maths         -> CoT (or a reasoning model)
Needs higher accuracy      -> + self-consistency (vote)
Answers must be verified   -> + self-evaluation pass
Large search space         -> Tree of Thoughts (code-driven)
```
