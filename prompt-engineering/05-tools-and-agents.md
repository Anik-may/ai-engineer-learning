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

Tool calling (also called function calling) lets the model ask your code to run a function. The model **never runs anything itself**. It outputs a structured request, and your code decides whether to run it.

```
1. You send: messages + tool definitions (name, description, JSON schema)
2. Model replies: tool_use {name: "get_order", input: {"order_id": "A123"}}
3. Your code runs get_order("A123") and sends back a tool_result
4. Model continues and either answers or calls another tool
5. Loop until the model returns a normal answer (or you hit a step limit)
```

```python
tools = [{
    "name": "get_order",
    "description": "Look up one order by its ID. Returns status, items, "
                   "shipping date. Use when the user asks about a specific order.",
    "input_schema": {
        "type": "object",
        "properties": {
            "order_id": {"type": "string", "description": "Format: letter + digits, e.g. A123"}
        },
        "required": ["order_id"]
    }
}]
```

An **agent** is this loop running for many steps, with the model choosing which tool to call next until the goal is done.

## Writing tool descriptions

To the model, a tool description is a prompt, and usually the most important one.

| Do | Don't |
| --- | --- |
| Say **what** it does, **when** to use it, and **when not to** | "Gets data" |
| Describe each parameter with format and example | Unlabelled `id: string` |
| Mention side effects ("sends an email, cannot be undone") | Hide side effects |
| Say what it returns and the errors it can give | Leave the output a mystery |
| Use clear, distinct names (`search_orders`, `refund_order`) | `tool1`, `do_action` |
| Merge overlapping tools | 5 tools that all "search" |

More rules:

- **Return useful errors.** "order_id must look like A123; got '123'" lets the model fix its own call.
- **Return compact results.** Return the 5 fields the model needs, not a 10,000-token raw API dump (see context budgeting, file 09).
- **Fewer, better tools.** Accuracy drops as the tool list grows.
- **Test the tools** with real tasks and read the transcripts to see which tool the model picks and why.

## MCP (Model Context Protocol)

MCP is an open standard for connecting models to tools and data. You build a tool server once, and any MCP client (Claude, IDEs, agent frameworks) can use it.

- **Tools:** functions the model can call.
- **Resources:** data the app can load into context.
- **Prompts:** reusable prompt templates that the server offers.

From a prompt-engineering view, MCP tool descriptions follow the same rules as above. See the `mcp/` folder in this repo for details.

## Effort levels

Reasoning models let you choose **how much they think** before answering. This is usually a level (low / medium / high) or a thinking-token budget. The names differ by provider.

| Effort | Use for | Trade-off |
| --- | --- | --- |
| Low | Classification, extraction, simple Q&A | Fast and cheap |
| Medium | Most coding and analysis | Balanced |
| High | Hard maths, complex debugging, planning | Slow, expensive, best quality |

Start low and raise effort only when evals show a quality gain. Use the effort setting rather than prompt text like "think really hard".

## Spec-driven prompts

Instead of describing the output loosely, you hand the model a **formal spec**, such as:

- a schema
- an interface
- a test file
- acceptance criteria

The model writes to match the spec, and you can check the result automatically.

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

This works especially well for coding agents: give them the spec and tests first, then ask them to make the tests pass.

## Prompt chaining

Split a big task into steps. Each step is its own prompt, and one step's output becomes the next step's input.

```
[Extract key facts] -> [Check facts against source] -> [Draft report] -> [Polish tone]
```

Why chain instead of writing one large prompt:

- Each step is simpler, so you get **higher accuracy**.
- You can **test and debug each step** on its own.
- You can use **different models per step** (a cheap one for extraction, a strong one for reasoning).
- You can add **code checks between steps** (validate JSON, stop on errors).

Pass data between steps in XML tags, and keep each step's output only as long as the next step needs.

## Classification and routing

A first, cheap call classifies the request and sends it to the right specialised prompt, model or tool.

```python
ROUTER = """Classify the user request into exactly one category:
billing | technical | sales | other
<request>{msg}</request>
Answer with the category only."""

route = llm_small(ROUTER.format(msg=msg), temperature=0).strip()
handler = {"billing": billing_prompt, "technical": tech_agent,
           "sales": sales_prompt}.get(route, general_prompt)
```

Benefits:

- specialised prompts stay short and focused
- simple requests go to cheap models
- each route can be evaluated separately

Always include a fallback route, and log the router's decisions so you can find routing mistakes.
