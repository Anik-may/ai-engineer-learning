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

Code reads the output → ask for structure, not prose. Three levels, weakest to strongest:

| Level | How | Guarantee |
| --- | --- | --- |
| 1. Prompt only | "Return JSON with keys `name`, `email`" + example | Usually valid, sometimes not |
| 2. Prefill / tags | Start the assistant reply with `{`, or ask for `<json>...</json>` | Better, not guaranteed |
| 3. Native structured output | Pass a JSON Schema to the API's structured-output mode, or a tool's `input_schema` | Constrained to the schema |

Use level 3 whenever supported.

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

- **Enums beat free text** for anything code branches on.
- **`reasoning` field *before* the answer field** for CoT inside JSON. Fields generate in order → reasons first, answers second.
- **Escape value** like `"other"` or `"unknown"`. Without one → forced into a wrong category.
- **Always validate** your side, even in native mode. Valid structure ≠ correct content (file 11, Output Validation).

## Output limits

| Lever | What it does | Use it for |
| --- | --- | --- |
| `max_tokens` | Hard cap on generated tokens; output cut at the limit | Cost and latency ceilings, not style |
| Length instruction | "3 bullets", "under 80 words" | Shaping actual length |
| Stop sequences | Stops when this string appears | Ending at `</answer>` or `\nUser:` |
| Format examples | Show the wanted length | Most reliable length control |

Rules:

- `max_tokens` cuts **mid-sentence**; doesn't make answers shorter. Always check the stop reason (e.g. `max_tokens` or `length`) and handle truncation.
- Word counts are approximate. Models count "bullets", "sentences", "paragraphs" better than words.
- Reasoning models count thinking tokens against the budget. Leave room or the visible answer is empty.

## API parameters

### Temperature

Controls randomness by scaling token probabilities before sampling.

| Value | Behaviour | Use for |
| --- | --- | --- |
| 0 to 0.3 | Focused, repeatable | Extraction, classification, code, maths |
| 0.5 to 0.8 | Balanced | Chat, summaries, explanations |
| 0.9 and up | Varied, creative, riskier | Brainstorming, fiction, many candidates |

Temperature 0 is **not** fully deterministic: hardware and batching cause small differences.

### Top-p (nucleus) and top-k

- **Top-k:** sample from the k most likely tokens.
- **Top-p:** sample from the smallest token set whose probabilities sum to ≥ p (e.g. 0.9).

Change **either temperature or top-p, not both**. Some newer models reject both or ignore one. Default top-p is fine for most work.

### Stop sequences

```python
stop_sequences=["</answer>", "\n\nHuman:"]
```

End generation exactly where the parser expects. Stop string usually **not** included in output.

### Repetition controls (frequency and presence penalty)

- **Frequency penalty:** lowers a token's chance in proportion to how often it appeared → less word-level repetition.
- **Presence penalty:** flat penalty once a token appeared at all → pushes towards new topics.

Typical range 0 to 1. High penalty damages code and structured output (they need repeated tokens). Not every provider offers these.

### Quick presets

```
Extraction / JSON:   temperature 0,   native schema, stop at closing tag
Support chat:        temperature 0.3-0.5, max_tokens ~500
Brainstorm:          temperature 0.9, ask for 10 ideas, then filter
Self-consistency:    temperature 0.7, n=5, vote
```
