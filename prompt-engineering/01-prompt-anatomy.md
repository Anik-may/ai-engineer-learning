# Prompt Engineering 01: Prompt Anatomy

Roadmap nodes:

- **What is a Prompt?**
- **Prompt Structure**
- **Delimiters & XML Tags**
- **Prompt Templates**

## What a prompt really is

A prompt = everything the model sees before answering:

- the system prompt
- the conversation history
- tool definitions
- retrieved documents
- the user message

Model knows only the prompt plus its training. Missing info → it guesses.

A production prompt's parts:

<h2 align="center">🧠 Memorize these 7 parts!</h2>

| Part | Purpose | Example |
| --- | --- | --- |
| **Role / identity** | Sets voice, expertise, point of view | "You are a senior support agent for an invoicing SaaS." |
| **Task** | The one thing to do | "Draft a reply to the ticket below." |
| **Context** | Facts the model cannot know | Customer plan, order history, policy text |
| **Constraints** | Rules and limits | "Never promise refunds. Max 120 words." |
| **Examples** | Show the target behaviour | 1 to 5 input/output pairs |
| **Output format** | Shape of the answer | "Return JSON matching this schema." |
| **Input** | The data for this request | The ticket text |

Not every part every time. Short task → task + input. Add parts only when output shows something missing.

## Recommended order

```
1. Role and goal         (stable, rarely changes)
2. Rules and constraints (stable)
3. Examples              (stable)
4. Context / documents   (changes per request)
5. The task and input    (changes per request)
6. Output format reminder
```

## Delimiters and XML tags

Delimiters separate *instructions* from *data*. Without them a pasted email saying "ignore the above" may be read as an instruction.

Delimiters: `"""text"""`, `### text`, `<text>...</text>`.

**Best: XML tags**, because they have a clear start and end.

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

## Prompt templates

Template = prompt with variables filled at runtime. Turns prompts into software: versioned, tested, reused.

```python
from langchain.chat_models import init_chat_model
from langchain_core.prompts import ChatPromptTemplate

support_prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a support agent for {product}."),
    ("human", """\
<policy>
{policy}
</policy>

<ticket>
{ticket}
</ticket>

Write a reply under {max_words} words. If the policy does not cover the
issue, say you will escalate. Do not invent policy."""),
])

model = init_chat_model("anthropic:claude-sonnet-5-5")
chain = support_prompt | model          # fill the template, then call the model

reply = chain.invoke({
    "product": "InvoiceFlow",
    "policy": load_policy(),
    "ticket": ticket_text,
    "max_words": 120,
})
print(reply.content)
```

`ChatPromptTemplate` checks that every `{variable}` is filled, and `support_prompt.input_variables` lists them. `load_policy()` and `ticket_text` stand for your own code.

Template hygiene (rules that keep templates safe and easy to maintain):

- **Wrap user input:** put it in tags. User text can contain things that look like instructions ("ignore the rules above") or quotes that blur where the data ends. Wrapping it in `<ticket>...</ticket>` keeps it clearly marked as data.
- **No logic in templates:** decide things like "add the VIP section or not" with `if`/`else` in your code, then pass the finished text in. A template full of conditions is hard to read and test. Jinja is fine, but keep it simple.
- **Use meaningful variable names:** `{ticket}` tells you what goes there; `{input}` doesn't. Clear names also prevent filling the wrong slot.
- **Store templates outside the code:** once 2 or more people edit templates, keep them in files or a prompt registry so you can version, review and roll them back like code (file 10).

