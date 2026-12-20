# Context Engineering 04: Multi-Agent Context Sharing

## Why split context across agents

**The problem:** when one agent does a big task alone, everything it does stays in its context window. Every file it reads, every search result, every wrong path it tried. After 30 file reads and 10 searches, the window is full of things it no longer needs. That clutter is **noise**: it costs tokens and makes the model worse at the actual task (context rot).

### The fix: context isolation

Give each sub-task to a separate helper agent with its own window.

- The **orchestrator** is the main agent. It holds the goal and the plan, and hands out sub-tasks.
- A **subagent** is a helper. It starts with an empty window, does the messy work there, and sends back only a short answer. Then its window is deleted.

The noise stays with the subagent. The orchestrator only ever sees the answers.

```text
Orchestrator (holds: goal, plan, answers)
 ├── Subagent A: "find all callers of charge()"    → returns a 12-line list
 ├── Subagent B: "check test coverage of billing/" → returns a summary
 └── Subagent C: "draft a migration plan"          → returns the plan
```

Example: Subagent A might read 20 files to find the callers. Those 20 files fill **its** window, not the orchestrator's. The orchestrator gets just the 12-line list.

### Why it helps

- **The main window stays small.** The orchestrator gets a few short answers instead of 50k tokens of searching.
- **Mistakes stay inside the subagent.** If a subagent gets confused, or reads a file with harmful instructions, that stays in its own window and doesn't affect the main agent.

### The cost

Multi-agent setups use **several times more tokens** than one agent, because each subagent has its own window to fill.

- **Use it** when the work splits into independent parts: researching several topics at once, or working on separate modules.
- **Don't use it** for a simple task done in a fixed order, step by step. One agent is cheaper there.

## Giving subagents clear instructions (the "brief")

A subagent knows **only what you put in its brief**. A bad brief is the most common multi-agent failure: the subagent redoes work, goes out of scope, or returns the wrong shape.

```text
Goal:        What to find or do, and why it matters
Context:     What we already know or ruled out
Scope:       Which files/sources; what is out of bounds
Constraints: Read-only? Tool-call or time limit?
Output:      Exact format and length to return
Done when:   The stop condition
```

- Bad: *"Look into the billing bug."*
- Good: *"Find why `invoice.total` is off by 1 cent for EUR invoices. Tax calculation is ruled out (tests pass). Look at rounding in `src/billing/`. Read-only. Return the file, the line and a 3-sentence explanation."*

## Sharing patterns

| Pattern | How | Trade-off |
| --- | --- | --- |
| **Return values** | Subagent returns a summary to its parent | Simplest; parent controls everything. Default choice. |
| **Shared scratchpad** | Agents read/write `plan.md`, `findings.md` | Persistent and inspectable; agents can overwrite each other |
| **Shared store** | DB / vector store with namespaced keys | Scales; needs ownership and conflict rules |
| **Handoff** | One agent passes the conversation to another (e.g. triage → billing agent) | Natural for routing; decide how much history to pass |

Rules:

- **Summaries, not transcripts.** Pass conclusions and evidence (ids, paths), not the raw message history.
- **Need-to-know context.** Each agent gets only what its role needs, and only the tools its role needs.
- **Structured outputs between agents.** A schema (`{"file": ..., "line": ..., "reason": ...}`) is easier to merge and check than free text.
- **Log every handoff.** When the final answer is wrong, you need to see which agent received or produced the bad context.
