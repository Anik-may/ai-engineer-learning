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

### Pydantic pattern (Python)

```python
from pydantic import BaseModel, Field
from typing import Literal

class Ticket(BaseModel):
    category: Literal["billing", "bug", "account", "other"]
    urgency: Literal["low", "medium", "high"]
    summary: str = Field(max_length=200)
    needs_human: bool

schema = Ticket.model_json_schema()      # send this to the API
ticket = Ticket.model_validate_json(raw)  # validate what comes back
```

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

Three things to watch for:

- **`max_tokens` does not make the model write less.** The model does not plan around the limit. It writes as usual and the reply is chopped when the limit is hit. Every API reply includes a *stop reason* that says why the model stopped. If it says `max_tokens` (or `length` on some APIs), the reply was cut off, so your code should check for it and retry with a higher limit or tell the user.
- **Word counts are not exact.** Ask for "under 80 words" and you may get 95. Models are better at counting bullets, sentences and paragraphs, so ask for "3 sentences" when the length matters.
- **Reasoning models spend tokens on thinking.** The private thinking counts toward `max_tokens` too. If the limit is too low, the model uses all of it on thinking and the reply you see is empty. Set the limit high enough for both the thinking and the answer.
