# MCP 02: Protocol Basics

Matches spec `2026-07-28`.

## Messages are JSON-RPC 2.0

```json
{ "jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": {} }
```

| Kind | Looks like | Sent by |
| --- | --- | --- |
| Request | Has `id` and `method` | Client only |
| Response | Same `id`, plus `result` or `error` | Server only |
| Notification | Has `method`, no `id`, no reply | Both |

**Servers never send requests.** Server needs something from the client → MRTR (below).

## Stateless: every request stands alone

No `initialize` handshake, no session. Each request carries its own details in `params._meta`:

```json
"_meta": {
  "io.modelcontextprotocol/protocolVersion": "2026-07-28",
  "io.modelcontextprotocol/clientInfo": { "name": "MyAgent", "version": "1.0.0" },
  "io.modelcontextprotocol/clientCapabilities": {}
}
```

So:

- **Any server copy answers any request** → normal load balancer, no sticky sessions.
- **`tools/list` same for every connection.** May differ by caller permissions (token scopes).
- `ping` and `logging/setLevel` are gone.

## `server/discover`

**Required on every server.** Returns supported versions, capabilities, name. Client may call it first, or skip it. Unsupported version requested → `UnsupportedProtocolVersionError` plus the supported list.

## `resultType`

Every result has one:

- `"complete"`: final answer.
- `"input_required"`: server needs more input first.

## MRTR: how a server asks for input

1. Client sends `tools/call`.
2. Server replies `resultType: "input_required"` with `inputRequests` (the questions) and `requestState` (opaque string).
3. Client gets answers, e.g. by asking the user.
4. Client sends the **same request again** with a **new `id`**, plus `inputResponses` and the same `requestState`.
5. Server replies with the final result.

```json
{ "resultType": "input_required",
  "inputRequests": {
    "confirm": { "method": "elicitation/create",
                 "params": { "mode": "form", "message": "Cancel order A100?",
                             "requestedSchema": { "type": "object",
                               "properties": { "ok": { "type": "boolean" } } } } } },
  "requestState": "eyJ..." }
```

Server remembers nothing between the two calls → `requestState` holds everything. It comes back from the client → **untrusted: sign or encrypt it** (Python SDK does this).

## Keeping state: use handles

No session → no hidden memory. Need state (cart, browser page)? One tool returns a **handle**; later tools take it as an argument:

```
create_basket()           -> { "basket_id": "bsk_a1b2c3" }
add_item(basket_id, sku)  -> ...
```

Handle rules:

- **Check permission on every call.** A handle is a name, not a permission.
- **Random, hard to guess** (UUIDv4).
- **Expiry time**, stated in the tool description.
- **Expired or unknown** → clear tool error.

## Change notifications

Client opens one long request, `subscriptions/listen`, and picks what it wants: `toolsListChanged`, `promptsListChanged`, `resourcesListChanged`, `resourceSubscriptions`. Server streams matching notifications on it.

Progress and log messages for one request travel on that request's own response, not the listen stream.

## Caching

List and read results carry `ttlMs` (client cache time) and `cacheScope` (`"public"` or `"private"`). Return tools in the **same order** every time → helps client caching and LLM prompt caching.

## Error codes

| Code | Meaning |
| --- | --- |
| `-32601` | Method not found |
| `-32602` | Invalid params. Also unknown tool and resource not found |
| `-32020` | `HeaderMismatch`: HTTP header does not match the body |
| `-32021` | `MissingRequiredClientCapability` |
| `-32022` | `UnsupportedProtocolVersion` |

## Old and new side by side

| Topic | Up to `2025-11-25` | `2026-07-28` |
| --- | --- | --- |
| Connection | `initialize` handshake, session | None. Details on every request |
| Session header | `Mcp-Session-Id` | Removed |
| Server asks client | Server sends a request | `input_required`, client retries |
| Change notifications | GET stream, `resources/subscribe` | `subscriptions/listen` |
| Broken stream | Resume with `Last-Event-ID` | Send the request again, new `id` |
| Tasks | Experimental, in core | Official extension |
| Sampling, Roots, Logging | Active | Deprecated |

## Check yourself

1. Why is a stateless server easier to scale?
2. A tool needs the user to confirm. List the messages in order.
3. Where does a stateless server keep a shopping cart?
