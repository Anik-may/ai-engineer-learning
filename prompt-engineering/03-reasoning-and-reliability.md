# Prompt Engineering 03: Reasoning Techniques and Reliability

Roadmap nodes:

- **Reasoning Techniques**
- **Chain of Thought (CoT)**
- **Tree of Thoughts (ToT)**
- **Improving Reliability**
- **Self Consistency & Evaluation**

## What is a reasoning prompt?

A **reasoning prompt** is a prompt that asks the model to work through the problem before it gives the final answer, instead of asking for the answer alone.

- Normal prompt: *"What is 17 × 24?"*
- Reasoning prompt: *"What is 17 × 24? Work it out step by step, then give the answer."*

There is more than one way to ask a model to work through a problem. Each well-known way has a name, and each one is called a **reasoning technique**. This page covers three:

- **Chain of Thought (CoT):** the model writes one line of steps from the question to the answer.
- **Tree of Thoughts (ToT):** the model tries several different lines of steps and keeps the best one.
- **Self-consistency:** you ask the same question several times and take the answer that comes up most often.

## Why reasoning prompts work

An LLM cannot think silently before it answers. It produces one word at a time, and each new word is based only on the prompt and the words it has already written.

If you ask for the answer straight away, the model has to guess it in one jump. If you ask for the steps first, those steps are on the page when it reaches the answer, so it can build the answer from them instead of guessing.

## Chain of Thought (CoT)

Chain of Thought means asking the model to write out its steps, one after another, before it gives the answer. There are three common ways to do it.

> নিচের তিনটা উপায়ই **ordinary model**-এর জন্য প্রযোজ্য , অথবা এমন reasoning model-এর জন্য যার thinking বন্ধ করা আছে। এগুলা Reasonging model এর জন্য না কারণ Reasoning model নিজে থেকেই problem-টা ধাপে ধাপে solve করে, তাই সাধারণত শুধু question-টা পাঠালেই হয়। বিস্তারিত নিচে "CoT and reasoning models" অংশে দেখো।

### 1. Zero-shot CoT

"Zero-shot" means you give the model no examples. You only add one sentence to your prompt that tells it to show its steps before answering. This is the easiest version, so try it first.

```xml
<question>
  A shop sells pens at 3 for $2. How much do 18 pens cost?
</question>

<instructions>
  Work through the problem step by step and show each step.
  Then write the final answer on its own last line, in this form:
  Answer: $amount
</instructions>
```

The model replies with something like:

```
18 pens ÷ 3 pens per group = 6 groups.
6 groups × $2 = $12.
Answer: $12
```

Asking for a fixed last line ("Answer: ...") makes the final answer easy to find, for you and for code.

### 2. Few-shot CoT

"Few-shot" means you give the model a few solved examples before your real question. Each example shows the steps as well as the answer. The model copies that pattern, so it writes steps in the same style for the new question.

Use this with an ordinary model, when zero-shot gives steps that are messy, too long, or in the wrong format.

```xml
Solve the problem in <question> tags. Show the steps, then give the answer.
Follow the format of the examples below.

<examples>

  <example>
    <question>
      Tom has 5 apples. He gives away 2, then buys 4 more.
      How many apples does he have?
    </question>
    <steps>
      1. Tom starts with 5 apples.
      2. He gives away 2: 5 - 2 = 3.
      3. He buys 4 more: 3 + 4 = 7.
    </steps>
    <answer>7</answer>
  </example>

  <example>
    <question>
      A train ticket costs $8. Sara buys 3 tickets and pays with a $50 note.
      How much change does she get?
    </question>
    <steps>
      1. Three tickets cost 3 × $8 = $24.
      2. Change is $50 - $24 = $26.
    </steps>
    <answer>$26</answer>
  </example>

</examples>

<question>
  {{question}}
</question>
```

`{{question}}` is where your real question goes.

### 3. Structured CoT (best when code reads the answer)

Here the model puts its steps inside one pair of tags and the final answer inside another pair. The steps and the answer are then clearly separated, so your code can pick out the answer alone and never show the steps to the user.

```xml
<question>
  A shop sells pens at 3 for $2. How much do 18 pens cost?
</question>

<instructions>
  First, work through the problem step by step inside <thinking> tags.
  Then write only the final answer inside <answer> tags, with no explanation.
</instructions>
```

The model replies with something like:

```xml
<thinking>
  18 pens ÷ 3 pens per group = 6 groups.
  6 groups × $2 = $12.
</thinking>

<answer>$12</answer>
```

Your code reads what is inside `<answer>` and shows that to the user. It saves what is inside `<thinking>` to a log, so you can check the steps later if an answer is wrong.

### CoT and reasoning models

Some models are built to think before they answer. They are called **reasoning models**. Many other models have a setting, often called "extended thinking", that does the same thing when you switch it on. In both cases the model works through the problem privately first, then writes the answer. You do not have to ask for steps, because the model already does them.

So the three techniques above (zero-shot, few-shot and structured CoT) are for **ordinary models, or models with thinking switched off**. With a reasoning model you mostly do not need them, and the advice changes:

- **Do not tell the model which steps to take.** Note the difference from the prompts above. "Work through the problem step by step" lets the model choose its own steps. "First find the number of groups, then multiply by the price, then add tax" chooses the steps for it. With a reasoning model the second kind can make the answer worse, because the model's own plan is often better than yours. Give a short, general instruction instead, such as "think carefully about edge cases before answering".
- **Use the setting to control how much it thinks, not the prompt.** These models have a setting called *effort* or *thinking budget* (covered in file 05). Raise it for hard problems and lower it for easy ones. Writing "think very hard" in the prompt does much less than changing the setting.
- **Examples still help, but for a different purpose.** With an ordinary model, the solved examples in few-shot CoT are what make it write steps at all. A reasoning model already does the steps, so examples are only useful to show the kind of answer or reasoning style you want. Keep them as a guide, and do not demand that every answer follow the exact same steps.

### CoT pitfalls

Chain of Thought has three costs to keep in mind.

- **It costs more and is slower.** The steps are extra text the model has to write. You pay for every word of output, and a longer reply takes longer to arrive. For a simple question this is wasted money and time.
- **The written steps may not be the real reason.** The steps look like an explanation of how the model got its answer, but the model can reach an answer one way and write down steps that describe another way. So do not treat the steps as proof. Where a wrong answer would be serious (medical, legal, money), check the answer itself instead of trusting the steps.
- **Users may see the working by mistake.** The steps are usually rough and not meant for the user. Ask the model to put them inside tags (as in Structured CoT above), and have your code remove that part before showing the reply.

## Tree of Thoughts (ToT)

Chain of Thought follows one path from the question to the answer. If an early step is wrong, everything after it is wrong too.

Tree of Thoughts tries several paths, drops the weak ones, and continues only with the best.

It works in a loop:

1. **Propose:** ask the model for 3 different ways to start.
2. **Score:** ask the model to rate each one as *good*, *maybe* or *dead end*.
3. **Continue:** take the best one or two and ask for the next step.
4. **Repeat** until the problem is solved. If a path gets stuck, go back and try another.

This is usually run by your own code, not by one prompt: the code calls the model once to propose, again to score, and keeps track of which paths are still open.

Use it for puzzles and planning, where one wrong early step ruins the result. It needs many model calls, so it is slow and costly. For most tasks, CoT plus self-consistency is enough.

## Self-consistency

Self-consistency means asking the model the same question several times and keeping the answer it gives most often.

The idea: a model can make a slip in one reply, but it is unlikely to make the *same* slip every time. If five separate replies mostly agree, that answer is probably right.

### How to do it

1. **Send the same CoT prompt several times**, for example 5 times. Each call is separate, so the model does not see its earlier replies.
2. **Set the temperature above 0**, for example 0.7, so each reply works through the problem a little differently.
3. **Take the final answer out of each reply** and ignore the steps.
4. **Keep the answer that appears most often.** This is called the majority vote.

Example with the pens question, asked 5 times:

| Run | Final answer |
| --- | --- |
| 1 | $12 |
| 2 | $12 |
| 3 | $36 |
| 4 | $12 |
| 5 | $12 |

"$12" appears 4 times out of 5, so the final answer is $12. Run 3 made a mistake, and the vote removed it.

### In code

```python
from collections import Counter
from langchain.chat_models import init_chat_model

# temperature > 0 so the 5 runs can take different reasoning paths
model = init_chat_model("anthropic:claude-sonnet-5-5", temperature=0.7)

# 1-3. Ask 5 times (in parallel) and keep only the final answer from each reply.
replies = model.batch([prompt] * 5)
answers = [extract_answer(r.content) for r in replies]
# answers is now e.g. ["$12", "$12", "$36", "$12", "$12"]

# 4. Find the most common answer and how many times it appeared.
final, votes = Counter(answers).most_common(1)[0]   # "$12", 4

# How much the runs agreed: 4 out of 5 = 0.8
agreement = votes / len(answers)
```

`model.batch()` sends the 5 calls at the same time. `extract_answer` stands for your own function that pulls the final answer out of a reply (for example, the text inside `<answer>` tags).

## Self-evaluation (self-critique)

Model checks its own output in a second pass:

```xml
<question>
  {{question}}
</question>

<docs>
  {{source_documents}}
</docs>

<draft>
  {{draft_answer}}
</draft>

<instructions>
  Check the draft in <draft> against the question in <question>
  and the sources in <docs>:

  1. List any claim in the draft that the docs do not support.
  2. List any part of the question the draft does not answer.
  3. Write a corrected answer inside <final> tags.
</instructions>
```

Patterns:

- **Generate → critique → revise** (one or two rounds). Gains flatten quickly.
- **Verification questions:** model writes fact-check questions about its draft, answers them independently, fixes the draft (Chain-of-Verification).
- **Separate call** for critique. Same call → model approves its own work.

## Choosing

```
Simple task                -> no CoT
Multi-step / maths         -> CoT (or a reasoning model)
Needs higher accuracy      -> + self-consistency (vote)
Answers must be verified   -> + self-evaluation pass
Large search space         -> Tree of Thoughts (code-driven)
```
