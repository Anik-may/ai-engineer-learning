# Prompt Engineering: Lesson Summary

## 1. What a prompt is

- A prompt is **everything the model sees**: system prompt, history, tools, documents, user message. Missing info → the model guesses.
- **7 parts:** role, task, context, constraints, examples, output format, input. Use only the parts you need.
- **Order:** stable parts first (role, rules, examples), changing parts last (documents, task, input).
- **XML tags** separate instructions from data, so pasted text isn't read as an instruction.
- **Templates** = prompts with `{variables}`, filled at runtime. Wrap user input in tags, keep logic in code.

## 2. Writing good prompts

- Be specific, give the reason for each rule, say what TO do, and name the reader.
- One job per prompt. Steps as a numbered list. Say what a good answer must include.
- Allow "I don't know" → less hallucination.
- **Zero-shot** (no examples) first. Add **few-shot** examples (1–5) when format or edge cases are wrong.
- **System prompt** = rules for the whole conversation. **User message** = the task for this turn.

## 3. Reasoning

- **Chain of Thought:** "think step by step" before answering → better on multi-step problems. Costs more tokens.
- **Tree of Thoughts:** try several paths, score them, continue the best.
- **Self-consistency:** ask the same question several times, keep the most common answer.
- **Self-critique:** generate → critique (in a separate call) → revise.
- Reasoning models already think: don't dictate their steps.

## 4. Controlling outputs

- **Structured output:** define a Pydantic schema → get a validated object, not free text. Use enums, put a `reasoning` field first, always add an `"other"` option.
- **Length:** ask for it in the prompt ("3 bullets") or show examples. `max_tokens` only cuts the reply off; check the stop reason.

## 5. Tools and workflows

- **Tool calling:** the model asks for a tool, your code runs it, the result goes back to the model.
- **Tool descriptions** are prompts: clear names, when to use it, useful errors, compact results.
- **Chaining:** one task split into steps, each step reads the previous output.
- **Routing:** a cheap model labels the request, code sends it to the matching prompt.

## 6. Multimodal inputs

- Image first, then the question. Say what the image is, point to regions, crop to what matters.
- Audio → transcribe first. Video → sample frames, refer to timestamps.
- Weak spots: counting, exact positions, tiny text. Tell the model to mark unclear parts instead of guessing.
