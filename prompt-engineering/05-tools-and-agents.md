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

**Agent** = this loop over many steps, model choosing the next tool until the goal is done.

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

Open standard connecting models to tools and data. Build a tool server once; any MCP client (Claude, IDEs, agent frameworks) can use it.

- **Tools:** functions the model can call.
- **Resources:** data the app loads into context.
- **Prompts:** reusable templates the server offers.

MCP tool descriptions follow the same rules as above. Details: `mcp/` folder in this repo.

## Effort levels

Reasoning models let you choose **how much they think**: a level (low / medium / high) or a thinking-token budget. Names differ by provider.

| Effort | Use for | Trade-off |
| --- | --- | --- |
| Low | Classification, extraction, simple Q&A | Fast, cheap |
| Medium | Most coding and analysis | Balanced |
| High | Hard maths, complex debugging, planning | Slow, expensive, best quality |

Start low; raise only when evals show a quality gain. Use the setting, not prompt text like "think really hard".

## Spec-driven prompts

Instead of a loose description, hand the model a **formal spec**:

- a schema
- an interface
- a test file
- acceptance criteria

Model writes to the spec; result is checked automatically.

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

Great for coding agents: spec and tests first, then "make the tests pass".

## Prompt chaining

Big task → steps. Each step is its own prompt; its output is the next step's input.

```
[Extract key facts] -> [Check facts against source] -> [Draft report] -> [Polish tone]
```

Why chain instead of one large prompt:

- **Higher accuracy:** each step is simpler.
- **Test and debug each step** alone.
- **Different models per step** (cheap for extraction, strong for reasoning).
- **Code checks between steps** (validate JSON, stop on errors).

Pass data in XML tags; keep each output only as long as the next step needs.

## Classification and routing

A cheap first call classifies the request → right specialised prompt, model or tool.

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

- specialised prompts stay short, focused
- simple requests → cheap models
- each route can be evaluated separately

Always include a fallback route; log router decisions to find routing mistakes.
