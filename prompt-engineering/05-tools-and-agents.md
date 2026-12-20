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
- **Compact results.** The 5 fields needed, not a 10,000-token raw API dump.
- **Fewer, better tools.** Accuracy drops as the list grows.
- **Test tools** on real tasks; read transcripts for which tool gets picked and why.

## Chaining vs routing

Both replace one big prompt with several smaller calls, but they have different shapes:

```
Chaining: a line. Every request runs ALL steps.
    request -> step 1 -> step 2 -> step 3 -> answer

Routing: a fork. Every request runs ONE branch.
                             +-> billing prompt   -> answer
    request -> classifier ---+-> technical prompt -> answer
                             +-> sales prompt     -> answer
```

| | Chaining | Routing |
| --- | --- | --- |
| Use when | The **task** is too big for one prompt | **Requests** come in different kinds |
| First call outputs | Real content (facts, a draft) | Only a label (`"billing"`) |
| Next call reads | What the previous step **wrote** | The **original** message |

Quick test: does the second call work on what the first call wrote? Yes → chaining. No → routing.

## Prompt chaining

Split a task into steps; each step's output is the next step's input.

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain.chat_models import init_chat_model

model = init_chat_model("anthropic:claude-sonnet-5-5")

def step(template):
    return ChatPromptTemplate.from_template(template) | model | StrOutputParser()

extract = step("List the key facts in this document, one per line.\n<document>{document}</document>")
draft   = step("Write a one-page report using only these facts.\n<facts>{facts}</facts>")
polish  = step("Rewrite this report in a clear, formal tone. Do not add facts.\n<report>{report}</report>")

facts = extract.invoke({"document": doc})
if not facts.strip():                       # plain-code check between steps
    raise ValueError("no facts found")
report = draft.invoke({"facts": facts})     # gets only the facts, not the document
final = polish.invoke({"report": report})
```

- **Gains:** each prompt does one job well; you can print intermediate outputs to find the broken step; code can check between steps; each step can use a different model.
- **Risks:** mistakes travel forward (step 1 misses a fact → it is gone for good); more calls mean more latency and cost, so don't chain what one prompt already does well.

## Classification and routing

A cheap model labels the request; your code sends it to the one prompt built for that label.

```python
from typing import Literal
from pydantic import BaseModel

class Route(BaseModel):
    category: Literal["billing", "technical", "sales", "other"]

router = ChatPromptTemplate.from_template(
    "Classify the user request into exactly one category.\n<request>{msg}</request>"
) | init_chat_model("anthropic:claude-haiku-5-5", temperature=0).with_structured_output(Route)

msg = "I was charged twice for my subscription this month."
route = router.invoke({"msg": msg}).category            # -> "billing"

branches = {"billing": billing_chain, "technical": tech_agent, "sales": sales_chain}
answer = branches.get(route, general_chain).invoke({"msg": msg})   # original msg, not the label
```

Each branch (`billing_chain`, etc.) is its own prompt + model, built like `extract` above. **The model only picks the label; your code decides what happens next.**

- **Gains:** shorter, focused prompts; cheap models for easy categories; editing one branch can't break the others.
- **Risks:**
  - *Wrong label* → good prompt, wrong question. Describe each category with an example in the router prompt (`billing: charges, refunds. Example: "I was charged twice."`).
  - *No category fits* → always keep an `"other"` fallback.
  - *Silent errors* → log every label and periodically review a sample.

**Combine them:** routing picks a branch, and a branch can itself be a chain (e.g. technical: find fault → write fix → simplify wording).
