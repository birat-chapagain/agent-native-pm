# MCP: the latest version and what the clients support (Sonnet agent, web, 2026-12-11; not verified by the lead)

**Direct answer to Q1.** The latest spec is dated **2026-07-28** (released 28 Jul 2026, marked "Current"). No official "MCP 2" or "MCP 2.0" exists. The spec still uses dated revisions, but 2026-07-28 is a large breaking rewrite (stateless), and the SDKs went to 2.x for it, so that is probably what your owner means. VERIFIED, https://modelcontextprotocol.io/specification/versioning and https://github.com/modelcontextprotocol/modelcontextprotocol/releases (tags: 2026-07-28, 2026-07-28-RC, 2025-11-25, ...; no "v2" tag). The release blog says the release is not named "v2". VERIFIED, https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/blog/content/posts/2026-07-28-spec-ga/index.md

**What "v2" does match (all VERIFIED)**
- TypeScript SDK 2.5.0, 08 Dec (page shows day and month only), https://github.com/modelcontextprotocol/typescript-sdk/releases. v1.x is still patched (1.32.2, 23 Oct).
- Python SDK v2.0.0, 28 Jul, "supports the 2026-07-28 revision"; latest v2.3.0 on 02 Oct, https://github.com/modelcontextprotocol/python-sdk/releases. v1.x is in maintenance (security fixes only).
- Claude Code's "v2 runtime", built on TypeScript SDK 2.0 (see Q3).
- JSON-RPC 2.0 is unrelated (always used).
- Next spec release: targeted 30 Mar 2027 (roadmap, last updated 2026-11-16), https://modelcontextprotocol.io/development/roadmap. VERIFIED.

**Q2. Changes since 2025-06-18** (VERIFIED: https://modelcontextprotocol.io/specification/2025-11-25/changelog and https://modelcontextprotocol.io/specification/2026-07-28/changelog.md)

2025-11-25:
- URL-mode elicitation.
- Sampling with tools.
- Experimental tasks.
- Client ID Metadata Documents for client registration.
- Icons.
- JSON Schema 2020-12 as the default dialect.

2026-07-28 (breaking):
- No `initialize` handshake and no sessions (`Mcp-Session-Id` removed). Every request carries protocol version and client capabilities in `_meta`. Servers must implement `server/discover`.
- Servers no longer send JSON-RPC requests. Sampling, elicitation and roots now work as "multi round-trip requests": the server returns `resultType:"input_required"` and the client retries with `inputResponses`.
- Tasks moved out of core into an official extension, `io.modelcontextprotocol/tasks`. It uses `tasks/get` polling and `tasks/update`; `tasks/result` and `tasks/list` are gone. The roadmap says it may return to core later.
- `resources/subscribe` and the GET endpoint are replaced by one `subscriptions/listen` stream. `ping`, `logging/setLevel` and roots-changed notifications are removed. SSE resumability is removed.
- Streamable HTTP needs `Mcp-Method` and `Mcp-Name` headers. List results carry `ttlMs` and `cacheScope`.
- Tools: `outputSchema` and `structuredContent` are kept, and `structuredContent` may now be any JSON value. Tool results should also include the JSON as text. Per the roadmap, the content/structuredContent shape is to be redesigned.
- stdio is unchanged in shape: newline-delimited JSON-RPC, logs to stderr, shutdown by closing stdin. VERIFIED, https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio.md
- Auth: RFC 9207 `iss` validation is required for clients.
- **Deprecated** (earliest removal is the first revision on or after 2027-07-28): Roots, Sampling, Logging, Dynamic Client Registration (use Client ID Metadata Documents), HTTP+SSE transport, and sampling `includeContext` values. Nothing has been removed yet. VERIFIED, https://modelcontextprotocol.io/specification/2026-07-28/deprecated.md
- Implication for a tool server: do not build on sampling, roots or logging. Return tool results with `structuredContent` plus a text copy. Keep state in explicit handles, not sessions.

**Q3. Clients**

(a) Claude Code, VERIFIED, https://code.claude.com/docs/en/mcp (no date on the page; it mentions v2.1.339):
- Transports: stdio, HTTP (streamable), WebSocket. SSE is deprecated and only a fallback.
- Two runtimes: v1 on TypeScript SDK 1.x, and v2 on TypeScript SDK 2.0, which adds 2026-07-28 over HTTP and stdio. Falls back to the earlier handshake for older servers. Environment variables: `MCP_SDK_GENERATION`, `MCP_PROTOCOL_NEGOTIATION`.
- Supported: `list_changed` refresh, elicitation, tasks (needs 2026-07-28), `MAX_MCP_OUTPUT_TOKENS` (default 25,000), tool search on by default.
- Channels: a server on 2026-07-28 cannot deliver channel messages (stated on the page).
- Resources via @ mentions and prompts as slash commands: UNVERIFIED (only seen in a search summary of official pages).
- Sampling, subscriptions and structured output: not found on the parts I read. About 90k characters of the page went unread.
- Sub-agents inherit MCP tools by default, and the `mcpServers` frontmatter adds more. Plugin agents ignore `mcpServers`. Background sub-agents keep MCP tools. VERIFIED, https://code.claude.com/docs/en/sub-agents.md

(b) Codex CLI. Official docs are served from learn.chatgpt.com; developers.openai.com redirects there (308).
- https://learn.chatgpt.com/docs/extend/mcp?surface=cli, VERIFIED: stdio and Streamable HTTP only. Config is `[mcp_servers.<name>]` with `tool_timeout_sec` (default 60) and per-tool `output_token_limit`. OAuth supports Client ID Metadata Documents and Dynamic Client Registration. It reads the server's `instructions`. The page says nothing on spec version, resources, notifications, elicitation or sampling.
- https://learn.chatgpt.com/docs/agent-configuration/subagents, VERIFIED: sub-agents "inherit the parent's permissions, provider, and MCP servers". `mcp_servers` in a custom agent file does not override the parent. GitHub issues (#16475, #20135) report inheritance sometimes failing (UNVERIFIED, search results only).
- Changelog, https://learn.chatgpt.com/docs/changelog, VERIFIED: 0.177.1 is dated 2026-12-11. 0.174.0 (2026-12-04) "broadens the legacy fallback for MCP discovery over HTTP". 0.173.0 (2026-12-02) shares MCP connections by default. 0.172.0 lazy-starts stdio servers.
- UNVERIFIED (GitHub PR and issue summaries): 2026-07-28 support is an opt-in flag, `mcp_2026_07_28`, over Streamable HTTP only. Issue #62681 reports no `subscriptions/listen` use. I could not confirm that it is on by default.
- Safe design: tools over stdio that also work against both the 2025-11-25 and 2026-07-28 handshakes. Treat tasks, subscriptions and elicitation as optional extras.

**Q4. A2A and MCP:** complementary, not competing or merging. A2A says "A2A connects the agents to each other; MCP connects each agent to its own tools. Use both together." It names no official bridge, only a suggestion that A2A skills can be exposed as MCP-style resources. A2A v1.0 now sits under the Agentic AI Foundation (Linux Foundation). VERIFIED, https://a2a-protocol.org/latest/topics/a2a-and-mcp/ and https://a2a-protocol.org/latest/ (no explicit dates; the latest item is dated 2026/10/01).

**Pages tried and not fully opened**
- https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.0.0 (404).
- https://learn.chatgpt.com/docs/extend/subagents (404).
- The last 91k characters of the Claude Code MCP page were not read.
- The Codex changelog from July to October 2026 was not read.
- No Codex page states which MCP spec version is the default.
