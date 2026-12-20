# Prompt Engineering 05: Tools, Agents and Prompt Workflows

Roadmap nodes:

- **Tools & Agents**
- **Tool Calling**
- **MCP**
- **Writing Tool Descriptions**
- **Effort Levels**
- **Spec-Driven Prompts**
- **Prompt Chaining**
- **Classification & Routing**

## Tool calling

Tool calling (function calling): the model asks your code to run a function. Model **never runs anything itself**: it outputs a structured request; your code decides whether to run it.

```
1. You send: messages + tool definitions (name, description, JSON schema)
2. Model replies: an AIMessage with tool_calls [{name: "get_order", args: {"order_id": "A123"}}]
3. Your code runs get_order("A123") and sends back a ToolMessage with the result
4. Model continues and either answers or calls another tool
5. Loop until the model returns a normal answer (or you hit a step limit)
```

In LangChain, the `@tool` decorator builds the definition from the function: the name from the function name, the description from the docstring, the JSON schema from the type hints.

```python
from typing import Annotated
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage
from langchain.chat_models import init_chat_model

@tool
def get_order(order_id: Annotated[str, "Format: letter + digits, e.g. A123"],) -> dict:
    """Look up one order by its ID. Returns status, items, shipping date.
    Use when the user asks about a specific order."""
    return orders_db.get(order_id)

model = init_chat_model("anthropic:claude-sonnet-5-5").bind_tools([get_order])
messages = [HumanMessage("Where is my order A123?")]

for _ in range(10):                          # step limit
    ai_msg = model.invoke(messages)
    messages.append(ai_msg)
    if not ai_msg.tool_calls:                # normal answer, loop is done
        break
    for call in ai_msg.tool_calls:           # the model asked for a tool
        messages.append(get_order.invoke(call))  # runs it, returns a ToolMessage
```

**Agent** = this loop over many steps, model choosing the next tool until the goal is done. LangChain's `create_agent` (from `langchain.agents`) runs this loop for you: `create_agent(model, tools=[get_order])`.

## Writing tool descriptions

To the model, a tool description is a prompt, usually the most important one.

| Do | Don't |
| --- | --- |
| Say **what** it does, **when** to use it, and **when not to** | "Gets data" |
| Describe each parameter with format and example | Unlabelled `id: string` |
| Mention side effects ("sends an email, cannot be undone") | Hide side effects |
| Say what it returns and its possible errors | Leave the output a mystery |
| Use clear, distinct names (`search_orders`, `refund_order`) | `tool1`, `do_action` |
| Merge overlapping tools | 5 tools that all "search" |

Also:

- **Useful errors.** "order_id must look like A123; got '123'" → model fixes its own call.
- **Compact results.** The 5 fields needed, not a 10,000-token raw API dump (context budgeting, file 09).
- **Fewer, better tools.** Accuracy drops as the list grows.
- **Test tools** on real tasks; read transcripts for which tool gets picked and why.

## MCP (Model Context Protocol)

MCP is an open standard for how an AI application connects to external tools and data.

**The problem it solves.** Without a standard, every app needs its own integration code for every service: 5 apps and 10 services means 50 integrations. With MCP, each service is wrapped once as an **MCP server**, and any **MCP client** (Claude apps, IDEs, agent frameworks) can connect to it.

A server can offer three kinds of things. They differ in **who decides** to use them:

| Primitive | What it is | Who triggers it | Example |
| --- | --- | --- | --- |
| **Tools** | Functions with a name, description and JSON schema | The model, during the tool loop | `search_issues(query)` |
| **Resources** | Read-only data identified by a URI | The app, which loads it into context | a file, a database schema |
| **Prompts** | Reusable prompt templates with arguments | The user, usually by picking one | a `/review-pr` command |

**How it fits with tool calling.** MCP does not change the loop from the first section; it only changes where the tools come from:

```
1. Client connects to the server and asks: "which tools do you have?"
2. Client passes those definitions to the model as ordinary tools
3. Model emits a tool call
4. Client forwards the call to the server, which runs it and returns the result
5. Client sends the result back to the model
```

The model cannot tell an MCP tool from a local one. It sees only the name, description and schema, so the rules from "Writing tool descriptions" apply unchanged.

One extra risk: a third-party server's descriptions and results are text you did not write, entering your context. Connect only servers you trust (prompt injection: [mcp/08-security.md](../mcp/08-security.md)).

Full details: [mcp/](../mcp/) folder in this repo.

## Effort levels

A reasoning model works through a problem in hidden "thinking" tokens before it writes the answer. The **effort** setting controls how much of that thinking it does.

- **More thinking** helps on multi-step problems: the model can plan, try an approach, notice a mistake and correct it before answering.
- **It is not free.** Thinking tokens are billed as output tokens, and the user waits while they are generated.
- **On easy tasks it buys nothing.** A sentiment label does not get more correct with 5,000 tokens of reasoning.

The setting is an API parameter, not part of the prompt. It comes in two forms: a named level (low / medium / high, some providers add more) or a maximum thinking-token budget. Parameter names differ by provider.

| Effort | Use for | Trade-off |
| --- | --- | --- |
| Low | Classification, extraction, simple Q&A, routing | Fast and cheap; may miss multi-step reasoning |
| Medium | Most coding and analysis | Balanced default |
| High | Hard maths, complex debugging, long-horizon planning | Slowest and most expensive; best on hard problems |

In agents, effort also affects behaviour between steps: higher effort tends to mean more tool calls and more checking of its own work, so a whole run costs more, not just one reply.

How to choose:

1. Start at the lowest level that could plausibly work.
2. Run your evals. Raise the level only if quality measurably improves.
3. Set it per step, not per app: a router can run on low while the step that plans a refactor runs on high.

Use the setting, not prompt text. "Think really hard" is a vague hint the model may or may not act on; the parameter is the actual control, and it is the one you can measure and budget.

## Spec-driven prompts

A loose request like "write a function that parses invoices" leaves dozens of decisions open: which date format, what to do with a missing field, whether amounts keep the currency symbol. The model fills each gap with a guess, and you find the wrong guesses later.

A **spec-driven prompt** closes those gaps up front. You hand the model a formal specification, and the same spec gives you a way to check the result with code instead of by reading it.

| Spec form | What it pins down |
| --- | --- |
| Schema (JSON Schema, Pydantic) | The exact shape and types of the output |
| Interface / function signature | Inputs, outputs and names the code must expose |
| Test file | Concrete input → expected output pairs |
| Acceptance criteria | Rules a correct result must satisfy, as a checklist |

The more of the spec a machine can check, the better: a failing test is a clearer signal than "this doesn't look right".

Example: the bullet points settle the decisions the model would otherwise guess, and the tests define "done".

```markdown
## Spec: `parse_invoice(text) -> Invoice`
- Input: raw OCR text of one invoice
- Output: JSON matching <schema>...</schema>
- Dates: ISO 8601. Amounts: decimal strings, no currency symbols.
- Missing fields: null, never guessed.
## Acceptance tests
<tests>
...
</tests>
```

This works especially well with coding agents, because an agent can run the tests itself and keep going until they pass:

1. Write the spec and tests first (or have the model draft them, then review them yourself).
2. Ask the agent to implement until all tests pass.
3. Tell it **not to edit the tests** and to write a general solution. Otherwise a model can "pass" by weakening a test or hard-coding the expected values.
4. Run the tests yourself at the end.

## Prompt chaining

Prompt chaining splits a big task into a fixed sequence of smaller prompts. Each step is its own model call, and its output becomes part of the next step's input.

```
[Extract key facts] -> [Check facts against source] -> [Draft report] -> [Polish tone]
```

In this example, step 1 sees the source document and returns a list of facts. Step 2 sees the facts plus the source and removes anything unsupported. Step 3 sees only the verified facts and writes the report. Step 4 sees only the draft and fixes the tone.

Why chain instead of writing one large prompt:

- **Higher accuracy.** One prompt asked to extract, verify, write and polish at once tends to do each job half-well. A step with a single job gets the model's full attention.
- **Debuggable.** When the report is wrong, you can look at each intermediate output and see which step failed, then fix only that prompt.
- **A different model per step.** A small cheap model for extraction, a strong one for the reasoning step.
- **Code checks between steps.** Validate the JSON, check that every fact has a source quote, and stop or retry before a bad output flows downstream.

```python
facts = extract_chain.invoke({"document": doc})          # step 1
if not facts.items:                                      # code check between steps
    raise ValueError("no facts extracted")
verified = verify_chain.invoke({"document": doc, "facts": facts})   # step 2
report = draft_chain.invoke({"facts": verified})         # step 3: no raw document needed
```

Practical rules:

- **Wrap passed data in XML tags** (`<facts>...</facts>`) so the next prompt can tell data from instructions.
- **Pass only what the next step needs.** The drafting step gets the verified facts, not the whole source again. This saves tokens and stops the model drifting back to unverified material.
- **Have steps return structured output** when code or another prompt consumes it.

The costs: more calls means more latency and more total tokens, and an error in an early step carries through every later one. If one prompt already does the job reliably, do not chain it.

**Chain vs agent.** In a chain, *you* fix the steps in code. In an agent, the *model* chooses the next step. Prefer a chain when the steps are known in advance: it is cheaper, faster and more predictable.

## Classification and routing

A single prompt that tries to handle billing questions, technical bugs and sales enquiries grows long and handles each of them only moderately well. **Routing** fixes this: a cheap first call classifies the request, and your code then sends it to a prompt, model or tool specialised for that category.

```
request -> [router: which category?] -> billing chain
                                     -> technical agent
                                     -> sales chain
                                     -> general chain (fallback)
```

```python
from typing import Literal
from pydantic import BaseModel
from langchain_core.prompts import ChatPromptTemplate
from langchain.chat_models import init_chat_model

class Route(BaseModel):
    category: Literal["billing", "technical", "sales", "other"]

router_prompt = ChatPromptTemplate.from_template(
    "Classify the user request into exactly one category.\n"
    "<request>{msg}</request>"
)
small_model = init_chat_model("anthropic:claude-haiku-5-5", temperature=0)
router = router_prompt | small_model.with_structured_output(Route)

route = router.invoke({"msg": msg}).category
handler = {"billing": billing_chain, "technical": tech_agent,
           "sales": sales_chain}.get(route, general_chain)
answer = handler.invoke({"msg": msg})
```

What the code does:

- **`Route`** defines the only valid answers. `with_structured_output(Route)` forces the model to return one of the 4 labels, so there is no free text to parse or clean up.
- **The router uses a small model.** Picking a label is an easy task, and this call runs on every request, so it should be fast and cheap.
- **The dictionary lookup is plain code.** The model only chooses a label; your code decides what that label triggers.
- **`.get(route, general_chain)`** is the fallback: `"other"`, or any label without a handler, goes to a general chain instead of crashing.

Benefits:

- **Short, focused prompts.** The billing prompt holds only billing rules and examples, so it is easier to write and to follow.
- **Cost matches difficulty.** Simple requests go to cheap models; only the hard categories pay for a strong model or an agent.
- **Each route is evaluated separately.** You can improve the billing prompt without risking a regression in the technical one.

Things to get right:

- **A wrong route ruins the whole answer**, however good the handler is. Give each category a one-line definition and an example or two in the router prompt, especially where categories overlap.
- **Always include a fallback route** for requests that fit no category.
- **Log every router decision** and review the mistakes. The router is a classifier, so test it like one: a labelled set of requests and an accuracy score.
- **A router need not be an LLM.** Keyword rules or embedding similarity are cheaper and faster when categories are easy to tell apart.
