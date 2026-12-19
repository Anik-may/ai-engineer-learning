# MCP 01: What MCP Is

Checked against official docs, 21 November 2026 (spec `2026-07-28`, Python SDK v2). Unchecked parts marked **Not checked**.

## The problem and the idea

AI apps need tools and data: search a database, read a file, create a ticket. Before MCP, each app built each connection its own way → M apps × N systems = M × N work.

**MCP (Model Context Protocol)**: open standard that fixes this. A system shares its features once, as an **MCP server**; any MCP app can use it. M × N → M + N.

## Three roles

| Role | What it is | Example |
| --- | --- | --- |
| **Host** | The AI app the user talks to | A chat app, an IDE assistant, your agent service |
| **Client** | Connector inside the host. One per server | The `Client` object your agent creates |
| **Server** | Program offering tools, resources and prompts | A CRM server, a GitHub server, your own |

```
┌───────────────── Host (AI app) ─────────────────┐
│                                                 │
│  ┌─────┐    ┌────────────┐    ┌──────────┐      │  stdio   ┌───────────────┐
│  │ LLM │◄──►│            │◄──►│ Client A │──────┼─────────►│   Server A    │
│  └─────┘    │            │    └──────────┘      │          │ (local files) │
│             │ Agent loop │                      │          └───────────────┘
│             │            │    ┌──────────┐      │  HTTP    ┌───────────────┐
│             │            │◄──►│ Client B │──────┼─────────►│   Server B    │
│             └────────────┘    └──────────┘      │          │ (remote CRM)  │
│                                                 │          └───────────────┘
└─────────────────────────────────────────────────┘
```

**Model never talks to a server directly.** Host picks which tools the model sees, asks user approval, makes the call.

## What a server offers

| Feature | Who decides to use it | What it is |
| --- | --- | --- |
| **Tools** | The model | Functions to call: `search_orders`, `create_ticket` |
| **Resources** | The app | Read-only data with a URI: a file, a record |
| **Prompts** | The user | Prompt templates, often slash commands |

Most servers are mostly tools.

Client offers one thing back: **elicitation** → server asks the user for input mid-task (missing field, yes/no, login).

## When to use MCP

Use when:

- many apps or agents need the same integration,
- users bring their own tools into your app,
- another team owns the system,
- you want to plug into existing hosts (desktop assistants, IDEs).

Skip when one agent uses the tool and it lives in the same code → plain function tool is simpler.

## Versions

Each version is named by a date.

| Version | Main change |
| --- | --- |
| `2024-11-05` | First release. HTTP+SSE transport |
| `2025-03-26` | Streamable HTTP, OAuth authorization |
| `2025-06-18` | Structured tool output, elicitation |
| `2025-11-25` | Experimental tasks, URL-mode elicitation |
| `2026-07-28` | **Stateless.** No handshake, no sessions. MRTR. Tasks moved to an extension |

`2026-07-28` is current. Most online tutorials teach the old design: `initialize`, `FastMCP` or `ClientSession` → old.

## Words to know

- **JSON-RPC**: MCP's message format.
- **Transport**: how messages travel: stdio or Streamable HTTP.
- **Capability**: a feature a client or server declares.
- **MRTR**: Multi Round-Trip Requests. How a server asks the client for input.
- **Extension**: optional add-on outside the core (Tasks, MCP Apps).
- **SEP**: Specification Enhancement Proposal. How the spec changes.

## Check yourself

1. In your own agent project, what is the host, the client and the server?
2. Why does the model control tools but the app controls resources?
3. Give one case where a plain function tool is better than an MCP server.
