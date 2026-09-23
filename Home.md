# SQAI Wiki

**SQAI — Structured Query AI**: the deterministic, read-only structured-data tool for AI agents, with governed execution and replayable provenance. The model proposes meaning; SQAI controls execution — typed intent in, policy-checked deterministic execution, replayable results with full provenance out. **No raw SQL, no eval, no write path.** Source: [thyn-ai/sqai-mcp](https://github.com/thyn-ai/sqai-mcp) (Apache-2.0). Built on Algenta as the underlying deterministic execution substrate.

This repo carries the MCP server (`@thyn-ai/sqai-mcp`) plus the two packages it projects — `@thyn-ai/sqai` (product SDK: query plane + computation plane) and `@thyn-ai/sqai-ai-sdk` (the three Vercel AI SDK 7 tools the MCP server reads its surface from).

## Pick your path

| I want to… | Start here |
| --- | --- |
| **Use SQAI from an AI client** (Claude Desktop, Cursor, …) | [Getting Started](Getting-Started) → [MCP Server](MCP-Server) |
| **Use the SDKs directly** (`@thyn-ai/sqai`, AI SDK tools) | [packages/sdk](https://github.com/thyn-ai/sqai-mcp/tree/main/packages/sdk) · [packages/ai-sdk](https://github.com/thyn-ai/sqai-mcp/tree/main/packages/ai-sdk) |
| **Understand the trust boundary** (mirror, signed runtime, licensing) | [Architecture](Architecture) → [Security](Security) |
| **Report a bug or contribute** | [Contributing](Contributing) → [Security](Security) |
| **Releases & registries** (tags, npm, MCP Registry, Glama) | [Versioning & Releases](Versioning-and-Releases) |

Stuck? Check the [FAQ](FAQ), then [GitHub Issues](https://github.com/thyn-ai/sqai-mcp/issues).

## 60-second quickstart

```bash
npm i -g @thyn-ai/sqai-mcp @thyn-ai/sqai-cli   # the server + the login CLI (Node.js ≥ 22.12)
sqai login          # free community device registration — fully offline thereafter
sqai-mcp            # serve newline-delimited JSON-RPC 2.0 on stdio
```

Zero-config is valid: `npx @thyn-ai/sqai-mcp` answers `initialize` and `tools/list` with **no environment at all** — only execution is gated. Client config: [Getting Started](Getting-Started#client-config).

## The MCP server at a glance

**Three tools**, read straight off the AI-SDK tool objects (never forked): `listSources` (discovery — sources, exact fields, allowed operations, computation-catalog signatures), `queryData` (one deterministic read-only query or computation; large results truncate and stay retrievable via `result_id`), `explainQuery` (dry-run — resolved plan, `plan_hash`, validation, or a computation-signature check with a preview `invocation_hash`). All three: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`. Full table: [MCP Server](MCP-Server).

Introspection (`initialize`/`tools/list`) needs no credentials. Executing any of the three tools requires a free community login (`sqai login` / device registration) — fully offline thereafter; without it every `tools/call` returns a structured `login_required` error, never a crash.

## Architecture in one paragraph

This repo is a **mirror** of the MCP-facing slice of the private SQAI monorepo — the allowlisted `packages/{ai-sdk, mcp, sdk}` subtree, synced out on every change. The server's tool surface is *read*, not reimplemented: descriptions, Zod v4 input schemas, and execute functions come straight off the tool objects in `@thyn-ai/sqai-ai-sdk`. The query plane runs in-process; the computation plane provisions a **signed managed runtime bundle** on first use — verified against the embedded trust anchor and the current platform, fail-closed. The Algenta engine underneath stays closed and is separately licensed (see the repo `NOTICE`). Licensing runs on the shared platform: `sqai login` performs device registration for the free community plan, and the uniform gate checks the cached device key per call — licensing moves a signed token, never your data. Full picture: [Architecture](Architecture).

## Links

- Repo: [thyn-ai/sqai-mcp](https://github.com/thyn-ai/sqai-mcp) · npm: [`@thyn-ai/sqai-mcp`](https://www.npmjs.com/package/@thyn-ai/sqai-mcp) (0.1.18)
- MCP Registry: [`io.github.thyn-ai/sqai`](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.thyn-ai/sqai)
- Website: [sqai.com](https://sqai.com) · Docs: [docs.sqai.com](https://docs.sqai.com)
- SDKs: [`@thyn-ai/sqai`](https://www.npmjs.com/package/@thyn-ai/sqai) · [`@thyn-ai/sqai-ai-sdk`](https://www.npmjs.com/package/@thyn-ai/sqai-ai-sdk) · [`@thyn-ai/sqai-cli`](https://www.npmjs.com/package/@thyn-ai/sqai-cli)
