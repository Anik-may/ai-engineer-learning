# Prompt Engineering 09: Lean Context, Multi-Agent Context, Cost and Latency

Roadmap nodes:

- **Keeping Context Lean**
  - Context Compaction
  - Context Rot
- **Context Across Agents**
  - Context Isolation
  - Briefing Subagents
  - Multi-Agent Context Sharing
- **Cost & Latency**
  - Prompt Caching
  - Context Budgeting

## Context rot

As the context gets longer, the model gets **worse at using it**:

- recall of specific details drops
- instructions given early lose force
- the model gets distracted by old material

A model with a 1M-token window doesn't handle a full 1M-token window as well as it handles 20k well-chosen tokens.

Signs:

- the agent repeats earlier actions
- it forgets constraints from the start
- it mixes up files
- quality drops late in long sessions

## Context compaction

Compaction replaces old context with a **shorter version** that keeps what still matters.

| Technique | How |
| --- | --- |
| Summarise history | When the context reaches about 70 to 80% of the limit, summarise older turns into a `<summary>` block and drop the raw turns |
| Clear tool results | Old tool outputs (file dumps, search results) are the cheapest thing to remove. Keep a one-line note: "read auth.ts (login flow)" |
| Structured notes | The agent keeps `notes.md` / `progress.md` outside the context and reloads it as needed |
| Fresh start + handoff | End the session with a handoff note and start a new context from it |

A compaction prompt:

```
Summarise the conversation so far for your future self, who will continue the task.
Keep: the goal, decisions made and why, current state, open bugs, files changed,
next steps, and any user preferences. Drop: exploration that led nowhere and raw
tool output. Max 400 words.
```

Risk: the summary can lose a detail that turns out to matter. Keep the key facts (ids, paths, numbers) verbatim.

## Context across agents

### Context isolation

Give each sub-task its **own clean context window**. A subagent explores (reads 30 files, runs 10 searches), then returns a **short result**. The orchestrator never sees the noise, so its context stays lean.

```
Orchestrator (lean: goal, plan, results)
 ├── Subagent A: "find all callers of charge()" → returns 12-line list
 ├── Subagent B: "check test coverage of billing/" → returns summary
 └── Subagent C: "draft migration plan" → returns plan
```

Isolation also contains damage: a poisoned or confused subagent doesn't contaminate the main thread.

### Briefing subagents

A subagent knows **only what you tell it**. A bad brief is the most common reason multi-agent setups fail.

A good brief includes:

```
Goal:        What to find or do, and why it matters
Context:     What we already know / ruled out (don't make it redo work)
Scope:       Which files/sources, what is out of bounds
Constraints: Read-only? Time/tool-call limit?
Output:      Exact format and length of the result to return
Done when:   The stop condition
```

Bad brief: "Look into the billing bug." Good brief: "Find why `invoice.total` is off by 1 cent for EUR invoices. We've ruled out the tax calculation (tests pass). Look at rounding in `src/billing/`. Read-only. Return: the file, line and a 3-sentence explanation."

### Multi-agent context sharing

Ways for agents to share state:

| Pattern | How | Trade-off |
| --- | --- | --- |
| Return values | Subagent returns a summary to its parent | Simple. The parent controls everything |
| Shared files / scratchpad | Agents read and write `plan.md`, `findings.md` | Persistent, but agents can overwrite each other |
| Shared memory store | DB / vector store with namespaced keys | Scales, but needs conflict rules |
| Message passing | Agents send messages to each other | Flexible, harder to debug |

Rules:

- prefer **summaries over raw transcripts**
- give each agent **only the context its role needs**
- log every handoff so you can trace failures

Multi-agent setups use many more tokens than a single agent, so use them only when the task really parallelises.

## Prompt caching

Providers can cache the **processed prompt prefix**. When the next request starts with the exact same tokens, the cached part is much cheaper and faster.

How to benefit:

- **Put the stable parts first:**
  - system prompt
  - tool definitions
  - examples
  - big reference docs
- **Put the variable parts last:** user message, timestamps.
- **Keep the prefix byte-for-byte identical.** A timestamp, random id or reordered tools at the top breaks the cache for everything after it.
- Mark cache breakpoints where the API requires it (some providers cache automatically, others need explicit markers).
- Caches expire after a few minutes without use (TTLs vary by provider). Caching pays off for high-traffic or multi-turn workloads.
- Watch the cache-read and cache-write token counts in the API response to confirm it works.

## Context budgeting

Treat the window like a budget: give each part a share and enforce it in code.

```
Window: 200k tokens (example)        Budget
─────────────────────────────────────────────
System prompt + rules                  3k
Tool definitions                       5k
Project memory (CLAUDE.md)             2k
Retrieved docs                        20k   (top 5 after rerank)
Conversation history (compacted)      15k
Tool results (recent only)            25k
Reserved for output / thinking        30k
Headroom                              rest
```

Practices:

- **Count tokens** before each call and trim the lowest-value parts first, in this order:
  1. old tool output
  2. old history
  3. lower-ranked docs
- **Cap tool output size.** Truncate it with a note ("showing 50 of 2,300 rows, use filters").
- **Track cost per request** and per user. Long contexts quietly multiply your bill.
- **Choose the model per step:** cheap/fast for routing and extraction, strong for reasoning (file 05).
- **Latency levers:**
  - shorter prompts
  - caching
  - streaming
  - lower effort
  - parallel tool calls
  - smaller models
