# Context Engineering 04: Multi-Agent Context Sharing

Roadmap node: **Multi-agent Context Sharing**.

## Why split context across agents

One agent doing everything fills its own window with noise: 30 file reads, 10 searches, dead ends. **Context isolation** fixes this: each sub-task runs in its **own clean window** and returns only a **short result**.

```text
Orchestrator (lean: goal, plan, results)
 ├── Subagent A: "find all callers of charge()"    → returns a 12-line list
 ├── Subagent B: "check test coverage of billing/" → returns a summary
 └── Subagent C: "draft a migration plan"          → returns the plan
```

Two benefits:

- **The orchestrator stays lean.** It sees conclusions, not the 50k tokens of exploration behind them.
- **Damage stays contained.** A subagent that gets confused or poisoned doesn't contaminate the main thread.

Cost: multi-agent runs use **several times more tokens** than one agent. Use it when the work really splits into independent parts (parallel research, separate modules), not for a simple linear task.

## Briefing subagents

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
