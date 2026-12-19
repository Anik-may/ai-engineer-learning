# Prompt Engineering 01: Prompt Anatomy

Roadmap nodes:

- **What is a Prompt?**
- **Prompt Structure**
- **Delimiters & XML Tags**
- **Prompt Templates**

## What a prompt really is

A prompt is everything the model sees before it writes its answer:

- the system prompt
- the conversation history
- tool definitions
- retrieved documents
- the user message

The model only knows what is in the prompt plus its training. If the prompt does not include a piece of information, the model has to guess it.

A production prompt is usually built from these parts:

| Part | Purpose | Example |
| --- | --- | --- |
| Role / identity | Sets voice, expertise, point of view | "You are a senior support agent for an invoicing SaaS." |
| Task | The one thing to do | "Draft a reply to the ticket below." |
| Context | Facts the model cannot know | Customer plan, order history, policy text |
| Constraints | Rules and limits | "Never promise refunds. Max 120 words." |
| Examples | Show the target behaviour | 1 to 5 input/output pairs |
| Output format | Shape of the answer | "Return JSON matching this schema." |
| Input | The data for this request | The ticket text |

You do not need every part every time. A short task needs a task and an input. Add parts only when the output shows that something is missing.

## Recommended order

```
1. Role and goal         (stable, rarely changes)
2. Rules and constraints (stable)
3. Examples              (stable)
4. Context / documents   (changes per request)
5. The task and input    (changes per request)
6. Output format reminder
```

Why this order:

- **Stable content first** lets the provider cache the prefix (see file 09), which saves cost and latency.
- **Long documents before the question.** With long inputs, models answer better when the question comes after the material.
- **A format reminder at the end** helps because the end of the prompt is what the model reads last before it starts writing.

## Delimiters and XML tags

Delimiters separate *instructions* from *data*. Without them the model can mix up the two: a pasted email that says "ignore the above" may be read as an instruction.

Common delimiters:

- `"""triple quotes"""`
- `###`
- markdown headings
- XML tags

XML tags are the most robust because they have a named start and end:

```xml
<instructions>
Summarise the contract for a non-lawyer. Flag any auto-renewal clause.
</instructions>

<contract>
{{contract_text}}
</contract>

<output_format>
- 5 bullet summary
- "Risks:" section listing clauses with quotes
</output_format>
```

Rules for tags:

- Use descriptive names (`<contract>`, not `<data1>`). The tag names don't need to follow a standard.
- Refer to the tags in your instructions: "Using the text in `<contract>`...".
- Nest tags for hierarchy: `<documents><doc id="1">...</doc></documents>`.
- Ask for tagged output when you will parse it: "Put your reasoning in `<thinking>` and the final answer in `<answer>`."

## Prompt templates

A template is a prompt with variables filled in at runtime. Templates turn prompt writing into software: you can version them, test them and reuse them.

```python
SUPPORT_TEMPLATE = """\
You are a support agent for {product}.

<policy>
{policy}
</policy>

<ticket>
{ticket}
</ticket>

Write a reply under {max_words} words. If the policy does not cover the
issue, say you will escalate. Do not invent policy.
"""

prompt = SUPPORT_TEMPLATE.format(
    product="InvoiceFlow",
    policy=load_policy(),
    ticket=ticket_text,
    max_words=120,
)
```

Template hygiene:

- **Escape or wrap user input** in tags so that braces or quotes in the input do not break the template.
- **Keep the logic out of the template.** Do the `if`/`else` in code and pass in the final strings. Template languages like Jinja are fine, but keep them simple.
- **Name the variables after what they mean** (`{ticket}`, not `{input}`).
- **Store templates outside the code** once more than one person edits them (file 10).

## Checklist

- [ ] Can a smart new colleague do the task using only this prompt?
- [ ] Are instructions and data clearly separated?
- [ ] Is the stable part at the top and the variable part at the bottom?
- [ ] Is the output format stated explicitly?
