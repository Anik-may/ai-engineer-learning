# MCP 06: Transports and Deployment

## Two transports

| | stdio | Streamable HTTP |
| --- | --- | --- |
| Where the server runs | A subprocess the client starts | Its own service |
| Who can reach it | Only that client | Many clients over the network |
| Format | One JSON message per line on stdin/stdout | One HTTP POST per message |
| Auth | Secrets from environment variables | OAuth 2.1 (see `07`) |
| Best for | Local tools, desktop hosts, development | Remote and multi-user servers |

Old **HTTP+SSE** transport: deprecated, don't use.

### How to choose

| Situation | Transport |
| --- | --- |
| Reads local files or runs local commands | stdio |
| One developer, development only | stdio |
| Shared by a team or customers | Streamable HTTP |
| Needs per-user permissions | Streamable HTTP + OAuth |
| Called by your own backend agent | Streamable HTTP inside your network |

## stdio

- Client starts the server, talks over stdin/stdout.
- **stdout = protocol messages only.** Log to stderr.
- **No network** → safest for local tools.

## Streamable HTTP

- **One endpoint**, e.g. `https://example.com/mcp`, takes **POST**.
- **Response**: one JSON object (`application/json`) or a stream (`text/event-stream`) with progress then the final result. Client must accept both.

### Required headers

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: get_weather
```

| Header | Copies | Needed for |
| --- | --- | --- |
| `MCP-Protocol-Version` | The version in `_meta` | Every POST |
| `Mcp-Method` | `method` | Every request |
| `Mcp-Name` | `params.name` or `params.uri` | `tools/call`, `resources/read`, `prompts/get` |
| `Mcp-Param-{Name}` | A tool argument marked `x-mcp-header` | Only when the tool asks for it |

Why repeat the body in headers? → load balancers and firewalls route and rate-limit without parsing JSON. **Body is the truth**: mismatched header → HTTP 400, error `-32020`. **Never mark secret arguments `x-mcp-header`**: proxies read headers.

### Removed in `2026-07-28`

- The GET endpoint.
- `Mcp-Session-Id` and HTTP DELETE.
- Stream resume (`Last-Event-ID`). Broken stream → resend with a new `id`.

### Security rules from the spec

1. **Check the `Origin` header** → stops DNS rebinding (web page calling your local server). Wrong → 403.
2. **Local servers bind `127.0.0.1`**, not `0.0.0.0`.
3. **Authenticate every connection.**

## Deploying with the Python SDK

`mcp.run()` = one process. More → hand the app to an ASGI server:

```python
# server.py
app = mcp.streamable_http_app()
```

```bash
uvicorn server:app --host 0.0.0.0 --port 8000 --workers 4 \
  --proxy-headers --forwarded-allow-ips='<proxy address>'
```

Gotchas:

- **Host check.** Default accepts only `localhost` as `Host`. Real domain → `421 Misdirected Request` until you pass `transport_security=TransportSecuritySettings(allowed_hosts=[...], allowed_origins=[...])`. List both `"mcp.example.com"` and `"mcp.example.com:*"`.
- **Binding `0.0.0.0` turns that check off** → every Host and Origin accepted. Set the allow-list yourself.
- **`json_response=True`** → plain JSON, progress messages dropped.
- **`stateless_http`** matters only for old clients. New requests never use sessions.
- **Many copies** → same `RequestStateSecurity` key everywhere (see `04`), else an MRTR retry landing on another copy fails.
- **Health check:** `@mcp.custom_route("/health", methods=["GET"])`. Custom routes are **never authenticated** → keep them harmless.

### Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN pip install uv && uv sync --frozen --no-dev
COPY . .
ENV PYTHONUNBUFFERED=1
EXPOSE 8000
CMD ["uv", "run", "uvicorn", "server:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Proxies

- **No buffering for streams** (`X-Accel-Buffering: no` for Nginx).
- **Long `subscriptions/listen` streams** → SSE comment lines (`:`) as keep-alives, so idle timeouts don't close them.

## Production checklist

1. HTTPS in front.
2. Auth on every request.
3. Host and Origin allow-list.
4. No in-process state. State in a database or cache, per user.
5. Request size limit and timeouts.
6. Rate limit per user.
7. Health endpoint.
8. Logs to stderr with trace ids. Pass OpenTelemetry context along.
9. Proxy does not buffer streams.
10. Secrets from a secrets manager, never in the image.

**Scaling**: stateless → add copies behind a load balancer. Minutes-long tools → Tasks extension (see `09`).

## Check yourself

1. Why does `print()` break a stdio server?
2. What stops a bad web page from calling an MCP server on localhost?
3. Why can a `2026-07-28` server sit behind a simple round-robin load balancer?
