# MCP 07: Authorization

Hardest MCP topic; common senior interview question.

## Basics

- Authorization is **optional**.
- **HTTP only.** stdio servers read secrets from the environment.
- Built on **OAuth 2.1**.

## Who is who

| OAuth role | In MCP |
| --- | --- |
| Resource server | The MCP server. It accepts tokens |
| Client | The MCP client. It acts for the user |
| Authorization server | Gives out tokens. Often your identity provider |
| Resource owner | The user |

Key point: MCP server **only checks tokens**, never issues them.

## The flow, step by step

1. Client calls the server with no token.
2. Server replies **401** and says where to look:

   ```http
   WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource",
                            scope="files:read"
   ```

3. Client reads that URL (**Protected Resource Metadata**, RFC 9728) → names the authorization server.
4. Client reads the authorization server's metadata (RFC 8414 or OpenID Connect Discovery).
5. Client gets a client id (see below).
6. Client starts login with **PKCE** and the **`resource`** parameter (RFC 8707), naming the MCP server.
7. User logs in and consents in the browser.
8. Browser returns a code and `iss`. Client checks `iss` is the expected issuer (RFC 9207).
9. Client swaps code for access token, sending `resource` again.
10. Client sends the token on **every** request: `Authorization: Bearer <token>`

## Three ways to get a client id

| Way | Status | How |
| --- | --- | --- |
| **Client ID Metadata Document (CIMD)** | Preferred | The `client_id` is an HTTPS URL. The auth server reads a JSON file about the client from it |
| Pre-registration | Fine | Client id set up by hand before |
| Dynamic Client Registration (RFC 7591) | **Deprecated** | Client POSTs to `/register` |

## Server rules

1. Publish Protected Resource Metadata.
2. **Token made for this server?** (audience check).
3. Missing, bad or expired token → 401.
4. Missing scope → 403 with `error="insufficient_scope"`.
5. **Never accept a token made for another service.**
6. **Never forward the client's token to another API** (token passthrough) → use the server's own credentials.

## Client rules

1. **`resource`** in both login and token requests.
2. **PKCE.**
3. **Check `iss`** before using the code.
4. **Token in `Authorization` header**, never the URL.
5. **Token only to its own server.**
6. **Credentials per issuer.** Never reuse with another auth server.

## Scopes and step-up

- Start with the smallest scope set.
- Call needs more → server replies 403 naming the scope:

  ```http
  WWW-Authenticate: Bearer error="insufficient_scope", scope="files:write"
  ```

- Client logs in again for old + new scopes, then retries → **step-up authorization**.
- **Narrow scopes**: `orders:read`, `tickets:write`. Avoid `admin` or `*`.

| Code | Meaning |
| --- | --- |
| 401 | No token, or token bad or expired |
| 403 | Token is fine but lacks a scope or permission |

## In the Python SDK

```python
from pydantic import AnyHttpUrl
from mcp.server import MCPServer
from mcp.server.auth.middleware.auth_context import get_access_token
from mcp.server.auth.provider import AccessToken, TokenVerifier
from mcp.server.auth.settings import AuthSettings

class MyVerifier(TokenVerifier):
    async def verify_token(self, token: str) -> AccessToken | None:
        ...   # check signature, expiry, audience. Return None to reject

mcp = MCPServer(
    "support",
    token_verifier=MyVerifier(),
    auth=AuthSettings(
        issuer_url=AnyHttpUrl("https://auth.example.com"),
        resource_server_url=AnyHttpUrl("https://mcp.example.com/mcp"),
        required_scopes=["orders:read"],
        validate_token_resource=True,      # the audience check
    ),
)
```

`token_verifier` and `auth` always go together. Auth skipped on stdio and the in-memory test client.

## Check permissions twice

Token says **who** is calling. Each tool still checks **what they may touch**:

```python
@mcp.tool()
def get_order(order_id: str) -> Order:
    caller = get_access_token()                  # who is calling
    order = db.get(order_id)
    if order is None or order.owner != caller.client_id:
        raise ToolError("Order not found.")      # same message for both cases
    ...
```

**Never let the model enforce access rules.** Never trust a model-sent id without checking it against the caller.

## What to do in your projects

| Situation | Do this |
| --- | --- |
| Local stdio server | No OAuth. Read an API key from the environment |
| Internal HTTP server, only your backend calls it | A service token or mutual TLS inside the network |
| Multi-user or public HTTP server | Full OAuth with an identity provider |

**Don't hand-roll OAuth.** Use the SDK or a library.

## RFCs to know by name

| RFC | Topic |
| --- | --- |
| 7591 | Dynamic client registration (deprecated here) |
| 8414 | Authorization server metadata |
| 8707 | `resource` parameter |
| 9207 | `iss` in the response |
| 9728 | Protected resource metadata |

## Check yourself

1. Why must the client send `resource`?
2. What is token passthrough, and why is it forbidden?
3. A user with a valid token asks for another tenant's order. Where is it stopped?
4. What replaced Dynamic Client Registration?
