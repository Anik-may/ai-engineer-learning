# Prompt and Context Engineering

Notes on the [roadmap.sh Prompt & Context Engineering roadmap](https://roadmap.sh/prompt-engineering). Written 19 December 2026.

**Left out on purpose:**

- *Introduction*
- *LLM Basics*, including Model Types:
  - reasoning models
  - open vs closed
  - size and cost
  - model differences
- *Common Terminology*:
  - LLM
  - tokens
  - context window
  - RAG
  - embeddings
  - agent
  - hallucination
  - fine-tuning vs prompt engineering

**Code examples use [LangChain](https://docs.langchain.com/) (Python).** Models are created with `init_chat_model("provider:model")`, so you can switch provider by changing one string. To run them:

```bash
pip install langchain langchain-anthropic   # or langchain-openai, langchain-google-genai, ...
```

## Files in roadmap order

| # | File | Roadmap section | Topics |
| --- | --- | --- | --- |
| 01 | [Prompt Anatomy](01-prompt-anatomy.md) | Prompt Eng. Basics | What is a prompt, structure, delimiters and XML tags, templates |
| 02 | [Writing Prompts](02-writing-prompts.md) | Prompt Eng. Basics | How to write prompts, zero-shot, few-shot, system and role prompting |
| 03 | [Reasoning and Reliability](03-reasoning-and-reliability.md) | Reasoning Techniques | CoT, ToT, self-consistency, self-evaluation |
| 04 | [Controlling Outputs](04-controlling-outputs.md) | Controlling Outputs | Structured outputs, output limits, temperature, top-p/k, stop sequences, penalties |
| 05 | [Tools and Agents](05-tools-and-agents.md) | Tools & Agents | Tool calling, MCP, tool descriptions, effort levels, spec-driven prompts, chaining, routing |
| 06 | [Multimodal Inputs](06-multimodal-inputs.md) | Multimodal Inputs | Images, PDFs, audio and video prompting |
| 07 | [Anatomy of Context](07-context-anatomy.md) | Context Eng. Basics | Context sources, failure modes, context layer |
| 08 | [Retrieval and Memory](08-retrieval-and-memory.md) | Managing Context | Grounding, agentic search, JIT retrieval, memory, CLAUDE.md / AGENTS.md |
| 09 | [Lean Context, Multi-Agent, Cost](09-lean-context-multi-agent-cost.md) | Managing Context | Context rot, compaction, isolation, briefing subagents, caching, budgeting |
| 10 | [Evaluation and Management](10-evaluation-and-management.md) | Evaluation & Iteration | Eval sets, LLM-as-judge, regression, context eval, versioning |
| 11 | [Security and Safety](11-security-and-safety.md) | Security & Safety | Prompt injection, indirect injection, jailbreaks, defenses |

## The short version

1. **Be explicit.** Task, audience, format, what success looks like.
2. **Separate instructions from data** with XML tags.
3. **Use examples** to control format and edge cases.
4. **Let the model reason** on hard tasks (CoT or effort setting).
5. **Constrain the output** with schemas; validate in code.
6. **Curate the context.** Right tokens, not most tokens.
7. **Split big tasks** into chains, routes and subagents with clean contexts.
8. **Measure everything** against an eval set; re-run on every change.
9. **Version your prompts** like code.
10. **Assume injection.** Limit what the model can do, not only what it's told.

## How accurate is this

Techniques are stable and provider-neutral. These **differ by provider and change often**:

- API parameter names
- structured output modes
- effort levels
- caching rules

Check provider docs before relying on a specific parameter.
