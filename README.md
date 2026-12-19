# AI Engineer Learning Notes

Study material for the 26-week AI engineer roadmap. Written 20 November 2026.

## How the folders map to the roadmap

| Roadmap week | Topic | Where to study |
| --- | --- | --- |
| 3 | Evaluation basics | `langsmith/03`, `langsmith/04`, `langsmith/05` |
| 4 | Build the evaluated RAG assistant | `langsmith/04`, `langsmith/06` |
| 5 | Tracing, cost, latency | `langsmith/02`, `langsmith/07`, all of `langfuse/` |
| 6 | Guardrails and AI security | `mcp/08` plus `lessons/week-08` references |
| 7 | MCP and agent reliability | all of `mcp/` |
| 8 to 26 | One lesson per week | `lessons/week-08.md` to `lessons/week-26.md` |

## Folders

- `langsmith/` LangSmith, setup to production monitoring (8 files).
- `langfuse/` Langfuse, the open-source alternative (7 files).
- `mcp/` Model Context Protocol: protocol, servers, clients, auth, security (11 files).
- `lessons/` Weekly lessons for weeks 8 to 26 (19 files).
- `prompt-engineering/` Prompt and context engineering, following the roadmap.sh roadmap (11 files + index).

## How accurate is this

These tools change fast. **Verified** = checked against official docs on 20 November 2026. **From memory** = not checked, may be outdated; confirm in the docs before relying on it.

Recent changes older tutorials get wrong:

1. **MCP is stateless** (spec revision `2026-07-28`) → no `initialize` handshake, no sessions.
2. **MCP Python SDK is v2** → `FastMCP` is now `MCPServer`; `ClientSession` replaced by `Client`.
3. **LangChain MCP support moved** → from `langchain-mcp-adapters` into `langchain[mcp]`.

## Official docs

- LangSmith: https://docs.langchain.com/langsmith
- Langfuse: https://langfuse.com/docs
- MCP: https://modelcontextprotocol.io
- MCP Python SDK: https://py.sdk.modelcontextprotocol.io
