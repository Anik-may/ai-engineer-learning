# Context Engineering 02: State, History and Long Context

Roadmap nodes: **State & Historical Context**, **Long-Context Processing**.

## Context rot: why "just send everything" fails

Bigger windows don't mean the model uses them well. As the window fills:

- recall of specific details drops
- early instructions lose force
- old material distracts from the current step

**Lost in the middle:** models use information at the **start and end** of a long context better than information in the middle.

A full 1M-token window usually performs worse than 20k well-chosen tokens. Signs of rot in agents: repeating earlier actions, forgetting early constraints, mixing up files, quality dropping late in a session.

## State and history

The model has no memory between calls. "History" is the message list your code re-sends every turn, so it **grows linearly** and so does the cost.

Three ways to keep it under control, from simplest to best:

| Strategy | How | Loses |
| --- | --- | --- |
| **Sliding window** | Keep the last N messages or tokens | Everything older, including early decisions |
| **Summary + window** | Summarise old turns into one block, keep recent turns raw | Details the summary dropped |
| **External state** | Keep facts in a state object or file, not in chat text | Nothing, if you write the right fields |

### Summary + window

```python
from langchain_core.messages import SystemMessage, trim_messages

SUMMARY_PROMPT = """Summarise this conversation for your future self, who will continue the task.
Keep: the goal, decisions and why, current state, user preferences, open problems,
and all ids, paths and numbers exactly as written. Drop: dead ends and raw tool output.
Max 300 words."""

def compact(messages, model, limit=8000, keep_recent=4000):
    if model.get_num_tokens_from_messages(messages) < limit:
        return messages
    recent = trim_messages(messages, max_tokens=keep_recent, strategy="last",
                           token_counter=model, start_on="human")
    old = messages[: len(messages) - len(recent)]
    summary = model.invoke([SystemMessage(SUMMARY_PROMPT), *old]).content
    return [SystemMessage(f"<summary>{summary}</summary>"), *recent]
```

Rules:

- **Compact at 70–80% of your budget**, not at 100%. You need room for the summary call itself.
- **Keep ids, paths and numbers verbatim.** A summary that turns `order A-1234` into "the order" is the classic failure.
- **Clear old tool results first.** A 5,000-token file dump from 20 steps ago is the cheapest thing to drop. Leave a one-line note: `read auth.ts (login flow)`.

### External state (agents)

For long tasks, keep state **outside** the chat and re-inject only what the current step needs:

```python
from typing import TypedDict

class TaskState(TypedDict):
    goal: str
    plan: list[str]
    done: list[str]
    files_changed: list[str]
    open_questions: list[str]
```

Same idea as a `progress.md` file that the agent updates. Even if the whole history is wiped, a fresh context can resume from it. LangGraph's state + checkpointer is built for this.

## Long-context processing

When the input itself is long (contracts, codebases, transcripts):

### 1. If it fits: place it well

```text
<documents>              ← long material FIRST
  <doc id="1" source="contract.pdf">...</doc>
  <doc id="2" source="amendment.pdf">...</doc>
</documents>

<instructions>...</instructions>
<question>...</question> ← question LAST
```

- **Long docs at the top, question at the end.** This consistently improves answers on long inputs.
- **Tag each document** with id and source so the model can cite and you can check.
- **Quote first, then answer:** ask the model to copy the relevant passages into `<quotes>` before answering. It is forced to find the evidence, and unsupported claims are easy to spot.

### 2. If it doesn't fit (or fits badly): split it

| Pattern | How | Use for |
| --- | --- | --- |
| **Map-reduce** | Process each chunk separately, then combine the partial results | Summaries, extraction across a whole document |
| **Refine** | Read chunk 1 → draft; read chunk 2 → update draft; … | Order matters (narratives, logs) |
| **Retrieve** | Index chunks, pull only the relevant ones per question | Many questions over the same corpus (file 03) |

```python
chunks = splitter.split_text(contract)                     # e.g. 4k tokens each
partials = map_chain.batch([{"chunk": c} for c in chunks])  # runs in parallel
answer = reduce_chain.invoke({"partials": "\n\n".join(partials)})
```

**Chunk on natural boundaries** (headings, sections, functions), not fixed character counts. A clause split in half is a clause the model never reads whole.

## Prompt caching

Providers can cache the processed **prefix** of a prompt. If the next call starts with exactly the same tokens, that part is much cheaper and faster.

- **Stable first, variable last:** system prompt → tools → examples → big reference docs → history → new message. (The same order as good context design.)
- **Byte-for-byte identical prefix.** A timestamp or random id near the top breaks the cache for everything after it.
- **Check it works:** look at the cache-read token counts in the API response.

## Context budgeting

Treat the window as a budget and enforce it in code:

```text
Window: 200k (example)            Budget
──────────────────────────────────────────
System prompt + rules                3k
Tool definitions                     5k
Memory / project notes               2k
Retrieved docs                      20k   (top 5 after rerank)
History (compacted)                 15k
Recent tool results                 25k
Reserved for reply + thinking       30k
```

- **Count tokens before every call.** When over budget, cut in this order: old tool output → old history → lower-ranked docs.
- **Cap tool output** with a note: `showing 50 of 2,300 rows, add filters`.
- **Track cost per request.** Long contexts quietly multiply the bill.
