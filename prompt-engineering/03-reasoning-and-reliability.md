# Prompt Engineering 03: Reasoning Techniques and Reliability

Roadmap nodes:

- **Reasoning Techniques**
- **Chain of Thought (CoT)**
- **Tree of Thoughts (ToT)**
- **Improving Reliability**
- **Self Consistency & Evaluation**

## Why reasoning prompts work

A model produces one token at a time. If it has to give the answer immediately, all the "thinking" must happen inside that single token. When it writes the steps first, each step becomes context for the next one, so the model has more computation and a scratchpad. This helps most with:

- maths
- logic
- multi-step planning
- problems with several constraints

It helps little with simple lookups or creative writing.

## Chain of Thought (CoT)

### Zero-shot CoT

Add one instruction:

```
Q: A shop sells pens at 3 for $2. How much do 18 pens cost?
Think step by step, then give the final answer on the last line as "Answer: $X".
```

### Few-shot CoT

Show worked examples that include the reasoning:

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

Your code reads `<answer>` and logs `<thinking>` for debugging.

### CoT and reasoning models

Reasoning models (and models with "extended thinking" turned on) already reason internally before they answer. With these models:

- Don't write long step-by-step scripts. A high-level instruction such as "think carefully about edge cases" often works better than telling the model each step.
- Control depth with the **effort / thinking budget** setting (file 05), not with prompt text.
- Few-shot examples of *how* to reason still help, but don't over-specify the steps.

### CoT pitfalls

- **Cost and latency:** more output tokens means more cost and a slower response.
- **Unfaithful reasoning:** the written steps aren't always the real reason for the answer. Don't use the steps as an explanation in high-stakes cases.
- **Leaking reasoning to users:** keep the reasoning in tags and strip it out before you show the answer.

## Tree of Thoughts (ToT)

CoT follows one line of reasoning. ToT works like a search algorithm:

- it explores **several branches**
- it scores them
- it continues with the best ones

```
Step 1  Generate 3 different approaches to the problem.
Step 2  For each approach, rate: likely to succeed / maybe / impossible, with reason.
Step 3  Expand the best 1 to 2 approaches one more step.
Step 4  Repeat until solved; backtrack if a branch dead-ends.
```

You can do this in one prompt ("imagine three experts each write one step, share it, and drop out if they are wrong"), but real ToT is **code-driven**. Your program:

- calls the model to propose next steps
- calls it again to evaluate them
- keeps the frontier of the best branches

When to use it:

- puzzles
- planning
- design choices where an early wrong step is costly

It's expensive, so for most tasks CoT plus self-consistency is enough.

## Self-consistency

1. Run the same CoT prompt **N times** with temperature > 0 (for example N=5, T=0.7).
2. Extract the final answer from each run.
3. Take the **majority vote**.

```python
answers = [extract_answer(llm(prompt, temperature=0.7)) for _ in range(5)]
final = Counter(answers).most_common(1)[0][0]
agreement = Counter(answers).most_common(1)[0][1] / len(answers)
```

The **agreement rate** is a free confidence signal: 5/5 means the answer is probably right, while 2/5 means you should flag it or escalate.

It only works when answers can be compared (numbers, labels, short facts). For free text, ask a model to pick the most consistent answer instead.

## Self-evaluation (self-critique)

The model checks its own output in a second pass:

```
Here is a draft answer in <draft>.
Check it against the question and the sources in <docs>:
1. List any claim not supported by the docs.
2. List any part of the question not answered.
3. Output a corrected answer in <final>.
```

Patterns:

- **Generate, then critique, then revise** (one or two rounds). Gains flatten quickly.
- **Verification questions:** the model writes fact-check questions about its draft, answers them independently, then fixes the draft (Chain-of-Verification).
- **Use a separate call** for critique. In the same call the model tends to approve its own work.

## Other reliability tools

| Technique | Idea |
| --- | --- |
| Prompt ensembling | Run several *different* prompts (different wording or examples) and vote |
| Calibration | Ask for a confidence score, then check on an eval set whether "80% confident" means right 80% of the time |
| Least-to-most | Ask the model to break the problem into sub-questions, then solve them in order |
| Step-back prompting | First ask the general principle ("what physics law applies?"), then solve the specific case |
| Debiasing | Balance example labels, shuffle the example order, tell the model not to rely on stereotypes |

## Choosing

```
Simple task                -> no CoT
Multi-step / maths         -> CoT (or a reasoning model)
Needs higher accuracy      -> + self-consistency (vote)
Answers must be verified   -> + self-evaluation pass
Large search space         -> Tree of Thoughts (code-driven)
```
