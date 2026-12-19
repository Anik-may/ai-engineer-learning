# MCP 03: Tools, Resources, Prompts, Elicitation

## Tools

Functions the model can call. **Model decides when; host decides whether.**

### Tool definition

| Field | Purpose |
| --- | --- |
| `name` | Unique id. 1 to 128 characters: letters, digits, `_`, `-`, `.` |
| `title` | Optional display name |
| `description` | What it does. **The model reads this to choose the tool** |
| `inputSchema` | JSON Schema for the arguments |
| `outputSchema` | Optional JSON Schema for the result |
| `annotations` | Optional hints: `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint` |

Clients must **not trust annotations** unless they trust the server.

### Call and result

```json
{ "method": "tools/call",
  "params": { "name": "get_weather", "arguments": { "location": "Dhaka" } } }
```

```json
{ "resultType": "complete",
  "content": [ { "type": "text", "text": "{\"temperature\": 32}" } ],
  "structuredContent": { "temperature": 32 },
  "isError": false }
```

- `content` types: `text`, `image`, `audio`, `resource_link`, `resource`.
- `structuredContent`: any JSON value. Tool has `outputSchema` → result **must** match.
- Also put the same data as JSON text in `content`, for older clients.

### Two kinds of error

| Kind | When | How | Model sees it? |
| --- | --- | --- | --- |
| Protocol error | Unknown tool, broken request, server crash | JSON-RPC `error` | Usually no |
| Tool error | API failed, bad value, business rule | Normal result with `isError: true` | Yes, so it can fix and retry |

Write tool errors as actionable advice: "Invalid date: must be in the future. Today is 2026-11-21."

### How to write good tools

1. **Action + object name**: `search_orders`, not `orders`.
2. **Say when to use it**, and when not to.
3. **Describe every parameter**: format and example.
4. **Few clear tools** beat many similar ones.
5. **Return only what's needed** → big results waste context.
6. **Limit and paginate** by default.
7. **Writes safe to retry** (idempotency key).
8. **Separate read and write tools** → hosts can approve them differently.

## Resources

Read-only data with a URI. **App or user** picks what to load.

- `resources/list`: what is available.
- `resources/read`: content for a URI (text or base64).
- `resources/templates/list`: URI patterns such as `orders://{order_id}`.
- Not found → error `-32602`.
- Updates → client asks for `resourceSubscriptions` on `subscriptions/listen`.

| Use a resource when | Use a tool when |
| --- | --- |
| It is data to read | It does an action or a calculation |
| The app or user picks it | The model should decide |
| It has a natural address | It takes free arguments |

## Prompts

Templates the **user** picks, often slash commands.

- `prompts/list`: names, descriptions, arguments.
- `prompts/get`: messages to send to the model.

## Elicitation

Server asks the user for input mid-request, via MRTR (see `02`) as an `elicitation/create` input request.

| Mode | Use for | How |
| --- | --- | --- |
| `form` | Simple input | A flat JSON Schema. The client shows a form |
| `url` | Login, payment, secrets | The client opens a URL in the browser. The data never passes through the model |

User can `accept`, `decline` or `cancel`.

Rules:

- **Never** ask for passwords, API keys or card numbers in form mode → URL mode.
- **Small forms**: simple fields only (text, number, yes/no, choice).
- **Handle decline and cancel** well.

## Small helpers

- **Progress**: `notifications/progress`, on the request's own response.
- **Cancel**: stdio → `notifications/cancelled`. HTTP → client closes the response stream.
- **Pagination**: `cursor` in, `nextCursor` out.
- **Tracing**: OpenTelemetry values (`traceparent`, `tracestate`, `baggage`) in `_meta` → one trace covers agent and server.

## Deprecated: do not build on these

| Feature | Use this |
| --- | --- |
| Sampling (server asks the client's model to write text) | Call an LLM API from the server |
| Roots (client tells the server which folders matter) | Pass paths as tool arguments, resource URIs or config |
| Logging over the protocol | Log to stderr, or use OpenTelemetry |
| HTTP+SSE transport | Streamable HTTP |

Still work for at least 12 months after the revision.

## Check yourself

1. Your tool's upstream API returns HTTP 500. Protocol error or tool error?
2. "Customer profile for id 123": tool or resource?
3. Why must login use URL mode, not a form?
