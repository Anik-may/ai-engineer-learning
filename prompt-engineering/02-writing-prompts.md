# Prompt Engineering 02: Writing Prompts and Prompting Approaches

Roadmap nodes:

- **How to Write Prompts**
- **Prompting Approaches**
- **Zero-Shot**
- **One-Shot / Few-Shot**
- **System Prompting**

## Ten rules for writing prompts

1. **Be explicit.** Models do what you say, not what you mean. "Write a function" gives you less than "Write a typed Python function with docstring, input validation and 3 pytest tests."
2. **Explain why.** "Keep it under 100 words *because it is shown in an SMS*" generalises better than a bare limit.
3. **Say what to do, not only what to avoid.** "Write in plain prose paragraphs" works better than "Don't use markdown."
4. **Give the audience.** "For a CFO" and "for a junior dev" produce very different answers from the same facts.
5. **One task per prompt** when quality matters. If a prompt has several jobs, split it into a chain (file 05).
6. **Number the steps** when the order matters.
7. **Define success.** "A good answer cites at least one section of the policy."
8. **Give the model a way out.** "If the information is not in the documents, say 'I don't know'." This reduces hallucination.
9. **Match the prompt style to the output style.** A prompt written in markdown gets markdown back. A prompt written in prose gets prose back.
10. **Iterate on failures, not on feelings.** Change one thing at a time and re-run the same test cases (file 10).

### Before and after

```
Bad:  Summarise this article.

Good: Summarise the article in <article> for busy product managers.
      - 3 bullets, each under 20 words
      - Lead with the business impact, not the technology
      - End with one line: "Action: ..." suggesting what a PM should do
      If the article has no business relevance, reply "Not relevant".
```

## Zero-shot

You give the task with no examples. Modern instruction-tuned models handle most common tasks well this way.

```
Classify the sentiment of this review as positive, negative or mixed.
Review: "Fast delivery, but the box was crushed."
Sentiment:
```

Use zero-shot first. Add examples only when the output format or edge-case behaviour is wrong.

## One-shot and few-shot

You show 1 to 5 input/output examples, and the model copies the pattern. This is the strongest tool for controlling:

- **format**
- **tone**
- **edge cases**

```xml
<examples>
<example>
<input>Refund not received after 10 days</input>
<output>{"category": "billing", "urgency": "high"}</output>
</example>
<example>
<input>How do I change my avatar?</input>
<output>{"category": "account", "urgency": "low"}</output>
</example>
<example>
<input>App crashes when exporting PDF, deadline today</input>
<output>{"category": "bug", "urgency": "high"}</output>
</example>
</examples>

<input>{{ticket}}</input>
```

How to pick examples:

- **Diverse:** cover different categories, lengths and tricky cases.
- **Balanced:** if 4 of 5 examples are "positive", the model leans positive.
- **Realistic:** use real data, not toy sentences.
- **Correct:** the model copies mistakes in examples, including typos and format slips.
- **Tagged:** wrap them in `<example>` so the model doesn't treat them as the input.
- **Varied order:** the last example has the most influence. Shuffle the examples when you evaluate.

Pitfall: the model copies surface features. If every example answer starts with "Great question!", every real answer will too.

## System prompting

The system prompt holds rules that apply to the **whole conversation**:

- identity
- tone
- policies
- tools
- output conventions

User messages hold the task for one turn.

```text
System:
You are Ledger, the finance assistant for Acme's internal tools.
- Audience: finance staff, comfortable with accounting terms.
- Answer only from the documents provided in each turn; cite doc ids.
- If a request involves moving money, refuse and point to the approvals portal.
- Format: short paragraphs, tables for numbers, no emojis.
```

Tips:

- **Role prompting** ("You are a tax lawyer...") focuses vocabulary and depth. A specific role ("a staff SRE reviewing a postmortem") works better than a generic one ("an expert").
- **Contextual prompting** means giving background: who the user is, what the product is and why the task exists. It's often the cheapest quality gain.
- Put **stable rules** in the system prompt and **per-request data** in the user turn.
- Don't overload the system prompt. Hundreds of rules dilute each other. Keep only the rules that change behaviour in tests.
- Shouting (`CRITICAL`, `MUST`, capital letters everywhere) makes newer models over-apply a rule. State it calmly and give the reason.

## Picking an approach

| Situation | Start with |
| --- | --- |
| Common task, free-form output | Zero-shot |
| Strict format or house style | Few-shot (2 to 5 examples) |
| Same rules across many turns | System prompt |
| Domain-specific judgement | Role + context + few-shot |
| Multi-step logic or maths | Reasoning techniques (file 03) |
