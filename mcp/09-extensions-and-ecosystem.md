# MCP 09: Extensions and Ecosystem

Overview only. Read the linked pages before building.

## Extensions

Optional add-ons outside the core. **Both sides must support one** to use it. Clients list extensions on each request; servers in `server/discover` (field `extensions`).

### Tasks (`io.modelcontextprotocol/tasks`)

Long jobs: a ten-minute report, a big import.

- Server returns a **task handle** instead of the final result.
- Client checks it with `tasks/get`.
- Client sends input mid-task with `tasks/update`.
- **Handle persists** → client can disconnect and come back.

Use when a tool may outlast a normal request timeout. Shorter work → progress notifications.

Old tutorials show `tasks/result` and `tasks/list`: both gone.

Docs: https://modelcontextprotocol.io/extensions/tasks/overview

### MCP Apps

Server sends **interactive UI** (charts, forms, players); host shows it in the chat.

Docs: https://modelcontextprotocol.io/extensions/apps/overview

### Others

- **Skills over MCP**: step-by-step instructions for agent workflows.
- **Auth extensions**: extra authorization methods, repo `modelcontextprotocol/ext-auth`.

MCP site's **Extension Support Matrix** → which hosts support which extension.

## The MCP Registry

Official public list of MCP servers.

- Authors publish a server description and how to install or reach it.
- **Publishing requires proving namespace ownership.**
- Hosts read it so users can find servers.

**A registry listing does not mean a server is safe.** Review it yourself.

Docs: https://modelcontextprotocol.io/registry/about

## SDKs

Official SDKs in several languages; Python and TypeScript most used.

- Python: package `mcp`, v2. https://py.sdk.modelcontextprotocol.io
- TypeScript: `@modelcontextprotocol/sdk` (**Not checked**).

## Hosts and reference servers

- **Hosts**: desktop assistants, IDE assistants, coding agents. Support differs → check each one's spec version and features.
- **Reference servers** (filesystem, git, fetch) in the MCP GitHub organisation → read them to learn good tool design.

## MCP next to other protocols

| Protocol | Connects | Purpose |
| --- | --- | --- |
| MCP | Agent ↔ tools and data | Give a model context and actions |
| A2A (Agent2Agent) | Agent ↔ agent | Agents hand tasks to each other |
| Function calling | Model ↔ functions in the same app | Tool use, tied to one provider |

Complementary: MCP for tools, A2A to talk to other agents.

## How the spec changes

- Changes proposed as **SEPs** (pull requests).
- Feature status: Active, Deprecated or Removed. **Deprecated stays ≥ 12 months.**
- Each revision: changelog + deprecated-features list.

## Staying current

1. Read the changelog for each new revision: https://modelcontextprotocol.io/specification/2026-07-28/changelog
2. Read "What's new" in the Python SDK docs after each big release.
3. **Check every tutorial's date.** Before mid-2026 → old stateful protocol, v1 SDK.

## Check yourself

1. When do you use Tasks instead of progress notifications?
2. Why is a registry listing not a safety promise?
3. MCP versus A2A, in one sentence.
