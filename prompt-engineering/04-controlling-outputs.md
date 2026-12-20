# Prompt Engineering 04: Controlling Outputs

Roadmap nodes:

- **Controlling Outputs**
- **Structured Outputs**
- **Output Limits**
- **API Parameters**
  - temperature
  - top-k / top-p
  - max tokens
  - stop sequences
  - repetition controls

## Structured outputs

A **structured output** is a reply in a fixed format that code can read, usually JSON, instead of free-flowing sentences.

### Pydantic pattern (LangChain)

```python
from typing import Literal
from pydantic import BaseModel, Field
from langchain.chat_models import init_chat_model

class Ticket(BaseModel):
    """Triage result for one support ticket."""
    category: Literal["billing", "bug", "account", "other"]
    urgency: Literal["low", "medium", "high"]
    summary: str = Field(max_length=200, description="One-sentence summary")
    needs_human: bool

model = init_chat_model("anthropic:claude-sonnet-5-5")
triage = model.with_structured_output(Ticket)   # sends the schema for you

ticket = triage.invoke(f"<ticket>{ticket_text}</ticket>")
ticket.category     # "billing": a validated Ticket object, not raw text
```

`with_structured_output` turns the Pydantic class into a JSON schema, sends it using the provider's native structured-output or tool-calling mode, and parses the reply back into a `Ticket`. The class docstring and `Field(description=...)` are sent too, so write them like prompts. Pass `include_raw=True` to also get the raw message and any parsing error instead of an exception.

Tips:

- **Enums beat free text** for anything code branches on.
- **`reasoning` field *before* the answer field** for CoT inside JSON. Fields generate in order → reasons first, answers second.
- **Escape value** like `"other"` or `"unknown"`. Without one → forced into a wrong category.
- **Always validate** your side, even in native mode. Valid structure ≠ correct content (file 11, Output Validation).

## Output limits

This section is about a **normal text reply**, where the model answers in plain sentences and you are not using a structured (JSON / Pydantic) output.

There are four ways to control how long that reply is. They do different jobs.

- **Length instruction.** Say the length you want in the prompt, such as "answer in 3 bullets" or "under 80 words". This is the normal way to get a shorter or longer reply.
- **Examples.** Show one or two sample replies of the length you want. The model copies their length. This is the most reliable way.
- **`max_tokens`.** An API setting for the largest number of tokens the model may write. When the reply reaches that number, it is cut off, even in the middle of a sentence. Use it as a safety limit on cost and waiting time, not as a way to get short answers.
- **Stop sequences.** An API setting where you give a piece of text, such as `</answer>`. The model stops writing as soon as it produces that text. Use it to end the reply at an exact point.

In LangChain, `max_tokens` is set on the model and stop sequences go in `stop`:

```python
from langchain.chat_models import init_chat_model

model = init_chat_model("anthropic:claude-sonnet-5-5", max_tokens=500)

reply = model.invoke(
    "Answer in 3 bullets, then write </answer>.\n<question>...</question>",
    stop=["</answer>"],
)

# Why the model stopped. The key name depends on the provider.
reason = (reply.response_metadata.get("stop_reason")       # Anthropic
          or reply.response_metadata.get("finish_reason"))  # OpenAI and others
if reason in ("max_tokens", "length"):
    ...  # cut off: retry with a higher limit or warn the user
```

Three things to watch for:

- **`max_tokens` does not make the model write less.** The model does not plan around the limit. It writes as usual and the reply is chopped when the limit is hit. Every API reply includes a *stop reason* that says why the model stopped. If it says `max_tokens` (or `length` on some APIs), the reply was cut off, so your code should check for it and retry with a higher limit or tell the user.
- **Word counts are not exact.** Ask for "under 80 words" and you may get 95. Models are better at counting bullets, sentences and paragraphs, so ask for "3 sentences" when the length matters.
- **Reasoning models spend tokens on thinking.** The private thinking counts toward `max_tokens` too. If the limit is too low, the model uses all of it on thinking and the reply you see is empty. Set the limit high enough for both the thinking and the answer.
