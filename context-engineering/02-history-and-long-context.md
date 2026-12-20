# Context Engineering 02: State, History and Long Context

Roadmap nodes: **State & Historical Context**, **Long-Context Processing**.

## Context rot: why "just send everything" fails

The context window is how much text the model *can* read in one call. It is not how much it reads *well*. The model spreads its attention across every token you send, so the more you send, the less attention each part gets. This decline is called **context rot**.

What it looks like as the prompt gets longer:

- **Details get missed.** A fact the model would find easily in a 2-page prompt (an order ID, a function name) gets overlooked or misquoted in a 200-page one.
- **Early instructions weaken.** A rule from the system prompt ("never edit tests", "answer in JSON") gets ignored after many turns, because it is now a small part of a large prompt.
- **Old content gets in the way.** Outdated tool results, abandoned plans, or earlier drafts are still in the prompt, and the model may act on them instead of on the current task.

**Lost in the middle:** position matters too. Models use information at the **start** and **end** of a long prompt reliably, but often miss information placed in the middle.  So put the instructions and the most important material at the edges, not in the middle.

A full 1M-token window usually performs worse than 20k well-chosen tokens. Signs of rot in agents: repeating earlier actions, forgetting early constraints, mixing up files, quality dropping late in a session.

## State and history

The model has no memory between calls. "History" is the message list your code re-sends every turn, so it **grows linearly** and so does the cost.

Three ways to keep it under control, from simplest to best:

| Strategy | How | Loses |
| --- | --- | --- |
| **Sliding window** | Keep the last N messages or tokens | Everything older, including early decisions |
| **Summary + window** | Summarise old turns into one block, keep recent turns raw | Details the summary dropped |
| **External state** | Keep facts in a state object or file, not in chat text | Nothing, if you write the right fields |

### Context compaction (summary + window)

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

**The problem.** In a long agent task (say, 50 steps of refactoring a codebase), the chat history is where the agent "remembers" things. What was the goal? What's done? Which files did it touch? Once you trim or summarise that history, some of those facts can be lost.

**The idea.** Don't use the chat as the agent's memory. Keep the important facts in a separate, structured object that **your code** owns. Update it after every step. At the start of each step, build a fresh, short prompt from that object instead of re-sending the whole conversation.

The object is just a dictionary with fixed fields:

```python
from typing import TypedDict

class TaskState(TypedDict):
    goal: str                  # what we're trying to achieve
    plan: list[str]            # steps still to do
    done: list[str]            # steps finished
    files_changed: list[str]   # what has been touched so far
    open_questions: list[str]  # things to ask or check
```

How it's used in the loop:

```python
state: TaskState = {
    "goal": "Move auth from sessions to JWT",
    "plan": ["update login route", "update middleware", "fix tests"],
    "done": [], "files_changed": [], "open_questions": [],
}

while state["plan"]:
    step = state["plan"][0]
    prompt = f"""Goal: {state['goal']}
                 Done so far: {state['done']}
                 Files changed: {state['files_changed']}
                 Open questions: {state['open_questions']}

Current step: {step}"""
    result = run_agent_step(prompt)         # short prompt, no old chat

    state["done"].append(step)              # code updates the state
    state["plan"].pop(0)
    state["files_changed"] += result.files_changed
```

Each step gets a small, up-to-date prompt (a few hundred tokens), not 50 steps of chat. Facts can't be lost to trimming, because they never lived in the chat.

**Same idea, simpler:** a `progress.md` file that the agent reads at the start and rewrites as it goes. If the session crashes or the history is wiped, a new session reads the file and carries on where the old one stopped.

**In LangGraph** this is built in. The graph's *state* is the `TaskState` object, and a *checkpointer* saves it after every node (step), so a run can pause, crash or resume from the last saved point.

## Long-context processing

Sometimes the input itself is long: a contract, a codebase, a meeting transcript. First check one thing: **does the whole document fit in the context window?**

- **Yes, it fits** → send the whole thing, but arrange it well (part 1).
- **No, it's too big** → split it into pieces (part 2).

### 1. If it fits: send it whole, but arrange it well

Example: a 40-page contract (~30k tokens) and a 200k-token window. It fits, so you can send the whole contract in one call. But *how* you lay out the prompt changes the answer quality. Three rules:

**Rule 1: Document at the top, question at the bottom.**

```text
<documents>              ← long material FIRST
  <doc id="1" source="contract.pdf">...</doc>
  <doc id="2" source="amendment.pdf">...</doc>
</documents>

<instructions>...</instructions>
<question>What is the notice period?</question>  ← question LAST
```

The model pays most attention to the end of the prompt. If the question comes last, it's fresh when the model starts answering. If it came first, 30k tokens of contract would push it far back, and the model might lose track of what was asked.

**Rule 2: Give each document an id and a source.**
With `id="1" source="contract.pdf"`, the model can say *"the notice period is 60 days [doc 1]"*, and you can open doc 1 and check it.

**Rule 3: Ask for quotes before the answer.**
Tell the model: *"First copy the exact sentences that answer the question into `<quotes>`, then answer."*

```text
<quotes>"Either party may terminate with 60 days' written notice." [doc 1]</quotes>
Answer: The notice period is 60 days.
```

This forces the model to find the real text first instead of answering from a vague impression. And if the quotes don't support the answer, you can see it immediately.

### 2. If it doesn't fit (or fits badly): split it

| Pattern | How | Use for |
| --- | --- | --- |
| **Map-reduce** | Process each chunk separately, then combine the partial results | Summaries, extraction across a whole document |
| **Refine** | Read chunk 1 → draft; read chunk 2 → update draft; … | Order matters (narratives, logs) |
| **Retrieve** | Index chunks, pull only the relevant ones per question | Many questions over the same corpus |

```python
chunks = splitter.split_text(contract)                     # e.g. 4k tokens each
partials = map_chain.batch([{"chunk": c} for c in chunks])  # runs in parallel
answer = reduce_chain.invoke({"partials": "\n\n".join(partials)})
```

**Chunk on natural boundaries** (headings, sections, functions), not fixed character counts. A clause split in half is a clause the model never reads whole.

## Prompt caching

On every call, the model reads and processes the whole prompt from the start. But most of the prompt is the same each time: the system prompt, tools and docs are sent again on every turn.



**Prompt caching** lets the provider save its processed version of the start of the prompt (the **prefix**). If the next call starts with exactly the same text, that part is reused: much cheaper and faster.

- **Put stable things first, changing things last.** The cache matches from the start and stops at the first difference; everything after it is processed again at full price. Order: system prompt → tools → examples → big reference docs → history → new message. (The same order as good context design.)
- **The prefix must match exactly, byte for byte.** "if one single byte not match in context windo then the cache will be broken from that part.
- **Check that it's working.** The API response reports how many tokens came from the cache (e.g. `cache_read_input_tokens` in Claude's `usage`). If it stays at 0 on later calls, something near the top is changing.

**Is it automatic?** Depends on the provider:

| Provider | Automatic? |
| --- | --- |
| OpenAI | Yes, for long prompts (~1024+ tokens) |
| Google Gemini | Yes on newer models; explicit caches also available |
| Claude (Anthropic) | **No**: you turn it on with `cache_control` |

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
