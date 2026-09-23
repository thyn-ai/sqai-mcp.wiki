# Getting Started

Install the server, log in once, point your MCP client at it. Five minutes.

## Install

```bash
npm i -g @thyn-ai/sqai-mcp @thyn-ai/sqai-cli
```

**Node.js ≥ 22.12** required. Two packages, two binaries: `sqai-mcp` (the server) and `sqai` (the CLI — login, doctor, runtime verbs). Both are also runnable without a global install: `npx @thyn-ai/sqai-mcp` and `npx @thyn-ai/sqai-cli login`.

## Log in (once per machine)

```bash
sqai login        # free community login — device registration
```

One command registers this device on the free community plan and caches the device key locally. **Fully offline thereafter** — licensing moves a signed token, never your data. An API key (`SQAI_API_KEY`) works as the alternative credential for headless environments; it carries the semantics owned by `@thyn-ai/sqai`.

## Client config

Claude Desktop, Cursor, or any MCP host:

```json
{
  "mcpServers": {
    "sqai": {
      "command": "npx",
      "args": ["-y", "@thyn-ai/sqai-mcp"],
      "env": {
        "SQAI_SOURCES": "[{\"data\": \"./data/sales.csv\", \"name\": \"sales\"}]"
      }
    }
  }
}
```

Installed globally, the equivalent is `"command": "sqai-mcp"` with no `args`. Environment (all optional — **zero environment is a valid configuration**):

| Variable | Meaning |
| --- | --- |
| `SQAI_SOURCES` | JSON array of `SqaiSourceInput`: a path/URL string, an array of row objects, or `{ "data": …, "name": "…" }`. Sources **connect lazily** on the first tool call. |
| `SQAI_API_KEY` | API key for licensing / API mode. Not needed for introspection; required for execution unless `sqai login` has cached a device key. |
| `SQAI_DEPLOYMENT_URL` | Private deployment endpoint; selects deployment mode when present. |

A **malformed** `SQAI_SOURCES` fails fast at startup with a structured `invalid_sources_env` error on stderr — the server never serves a half-valid configuration.

## The licensing model

Introspection (`initialize`/`tools/list`) needs no credentials. Executing tools requires a free community login (`sqai login` / device registration) — fully offline thereafter. The gate is **uniform**: every `tools/call` for a registered tool runs the same device-login check the computation plane runs before provisioning its managed runtime — without it, every call returns a structured `login_required` error, local CSV reads included. That is by design: the license covers execution, not the data path, so the check is identical no matter where the bytes live.

## First query

With the client config above, ask your MCP host:

> Which region had the highest total revenue?

The model will call `listSources` to see the exact fields on `sales`, then `queryData` with a typed intent (aggregation + grouping — never raw SQL), and can call `explainQuery` first to show you the resolved plan and its `plan_hash` without executing. Large results truncate for context and stay retrievable via `result_id`.

Prefer code over an MCP host? The same three tools exist as Vercel AI SDK 7 tools:

```ts
import { generateText } from "ai";
import { createSQAI } from "@thyn-ai/sqai-ai-sdk";

const sqai = createSQAI({ sources: [{ data: "./data/sales.csv", name: "sales" }] });
const { text } = await generateText({
  model: "openai/gpt-5-mini",
  tools: sqai.tools(),
  prompt: "Which region had the highest total revenue?",
});
```

## Where next

- The three tools, annotations, and the structured error model: [MCP Server](MCP-Server)
- Where the runtime comes from and why the gate is uniform: [Architecture](Architecture)
- Product docs: [docs.sqai.com](https://docs.sqai.com)
