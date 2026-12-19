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

Longer context → model **worse at using it**:

- recall of specific details drops
- early instructions lose force
- old material distracts

A 1M-token window, full, is handled worse than 20k well-chosen tokens.

Signs:

- agent repeats earlier actions
- forgets early constraints
- mixes up files
- quality drops late in long sessions

## Context compaction

Replace old context with a **shorter version** keeping what still matters.

| Technique | How |
| --- | --- |
| Summarise history | At ~70 to 80% of the limit, summarise older turns into a `<summary>` block, drop raw turns |
| Clear tool results | Old tool outputs (file dumps, search results) are cheapest to remove. Keep a one-line note: "read auth.ts (login flow)" |
| Structured notes | Agent keeps `notes.md` / `progress.md` outside context, reloads as needed |
| Fresh start + handoff | End session with a handoff note, start new context from it |

Compaction prompt:

```
Summarise the conversation so far for your future self, who will continue the task.
Keep: the goal, decisions made and why, current state, open bugs, files changed,
next steps, and any user preferences. Drop: exploration that led nowhere and raw
tool output. Max 400 words.
```

Risk: summary loses a detail that matters. Keep key facts (ids, paths, numbers) verbatim.

## Context across agents

### Context isolation

Each sub-task gets its **own clean context window**. Subagent explores (reads 30 files, runs 10 searches), returns a **short result**. Orchestrator never sees the noise → stays lean.

```
Orchestrator (lean: goal, plan, results)
 ├── Subagent A: "find all callers of charge()" → returns 12-line list
 ├── Subagent B: "check test coverage of billing/" → returns summary
 └── Subagent C: "draft migration plan" → returns plan
```

Also contains damage: a poisoned or confused subagent doesn't contaminate the main thread.

### Briefing subagents

Subagent knows **only what you tell it**. Bad brief = most common multi-agent failure.

Good brief:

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

Sharing state:

| Pattern | How | Trade-off |
| --- | --- | --- |
| Return values | Subagent returns a summary to its parent | Simple; parent controls everything |
| Shared files / scratchpad | Agents read and write `plan.md`, `findings.md` | Persistent; agents can overwrite each other |
| Shared memory store | DB / vector store with namespaced keys | Scales; needs conflict rules |
| Message passing | Agents send messages to each other | Flexible, harder to debug |

Rules:

- prefer **summaries over raw transcripts**
- give each agent **only the context its role needs**
- log every handoff to trace failures

Multi-agent uses many more tokens than single agent → only when the task really parallelises.

## Prompt caching

Providers cache the **processed prompt prefix**. Next request starts with the exact same tokens → cached part much cheaper and faster.

How:

- **Stable parts first:**
  - system prompt
  - tool definitions
  - examples
  - big reference docs
- **Variable parts last:** user message, timestamps.
- **Prefix byte-for-byte identical.** A timestamp, random id or reordered tools at the top breaks the cache for everything after.
- **Cache breakpoints** where the API requires (some cache automatically, others need explicit markers).
- **Expiry:** a few minutes unused (TTLs vary by provider). Pays off for high-traffic or multi-turn workloads.
- **Verify** via cache-read and cache-write token counts in the API response.

## Context budgeting

Window = budget: each part gets a share, enforced in code.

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

- **Count tokens** before each call; trim lowest-value first:
  1. old tool output
  2. old history
  3. lower-ranked docs
- **Cap tool output.** Truncate with a note ("showing 50 of 2,300 rows, use filters").
- **Track cost per request** and per user. Long contexts quietly multiply the bill.
- **Model per step:** cheap/fast for routing and extraction, strong for reasoning (file 05).
- **Latency levers:**
  - shorter prompts
  - caching
  - streaming
  - lower effort
  - parallel tool calls
  - smaller models
