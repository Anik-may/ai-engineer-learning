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

If code reads the output, ask for a structure, not prose. There are three levels, from weakest to strongest:

| Level | How | Guarantee |
| --- | --- | --- |
| 1. Prompt only | "Return JSON with keys `name`, `email`" plus an example | Usually valid, sometimes not |
| 2. Prefill / tags | Start the assistant reply with `{`, or ask for `<json>...</json>` | Better, but still not guaranteed |
| 3. Native structured output | Pass a JSON Schema to the API's structured-output mode, or a tool's `input_schema` | Output is constrained to the schema |

Use level 3 whenever the provider supports it.

### JSON Schema example

```json
{
  "type": "object",
  "properties": {
    "category": { "type": "string", "enum": ["billing", "bug", "account", "other"] },
    "urgency":  { "type": "string", "enum": ["low", "medium", "high"] },
    "summary":  { "type": "string", "maxLength": 200 },
    "needs_human": { "type": "boolean" }
  },
  "required": ["category", "urgency", "summary", "needs_human"],
  "additionalProperties": false
}
```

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

- **Enums beat free text** for anything your code branches on.
- **Add a `reasoning` field *before* the answer field** if you want CoT inside JSON. The model generates fields in order, so it reasons first and answers second.
- Allow an escape value such as `"other"` or `"unknown"`. Without one, the model is forced into a wrong category.
- **Always validate** on your side, even with native mode. The structure can be valid while the content is wrong (file 11, Output Validation).

## Output limits

| Lever | What it does | Use it for |
| --- | --- | --- |
| `max_tokens` | A hard cap on generated tokens. Output is cut off at the limit | Cost and latency ceilings. Not a style control |
| Length instruction | "3 bullets", "under 80 words" | Shaping the actual length |
| Stop sequences | Generation stops when this string appears | Ending at `</answer>` or `\nUser:` |
| Format examples | Show the length you want | The most reliable length control |

Rules:

- `max_tokens` cuts the text **mid-sentence** and does not make answers shorter. Always check the stop reason (for example `max_tokens` or `length`) and handle truncated output.
- Word counts are approximate. Models are better at counting "bullets", "sentences" or "paragraphs" than words.
- Reasoning models count thinking tokens against the budget. Leave room, or the visible answer comes out empty.

## API parameters

### Temperature

It controls randomness by scaling the token probabilities before sampling.

| Value | Behaviour | Use for |
| --- | --- | --- |
| 0 to 0.3 | Focused, repeatable | Extraction, classification, code, maths |
| 0.5 to 0.8 | Balanced | Chat, summaries, explanations |
| 0.9 and up | Varied, creative, riskier | Brainstorming, fiction, generating many candidates |

Temperature 0 is **not** fully deterministic: hardware and batching still cause small differences.

### Top-p (nucleus) and top-k

- **Top-k:** sample only from the k most likely tokens.
- **Top-p:** sample from the smallest set of tokens whose probabilities add up to at least p (for example 0.9).

Change **either temperature or top-p, not both**. Some newer models reject requests that set both, or ignore one of them. The default top-p is fine for most work.

### Stop sequences

```python
stop_sequences=["</answer>", "\n\nHuman:"]
```

Use them to end generation exactly where your parser expects. The stop string itself is usually **not** included in the output.

### Repetition controls (frequency and presence penalty)

- **Frequency penalty:** lowers a token's chance in proportion to how often it has already appeared. This reduces word-level repetition.
- **Presence penalty:** a flat penalty once a token has appeared at all. This pushes the model towards new topics.

Typical range is 0 to 1. A high penalty damages code and structured output because those need repeated tokens. Not every provider offers these.

### Quick presets

```
Extraction / JSON:   temperature 0,   native schema, stop at closing tag
Support chat:        temperature 0.3-0.5, max_tokens ~500
Brainstorm:          temperature 0.9, ask for 10 ideas, then filter
Self-consistency:    temperature 0.7, n=5, vote
```
