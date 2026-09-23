# FAQ

## Is SQAI free?

The packages in this repo are Apache-2.0 open source, and the MCP tools execute under the **free community plan** — free on 1 machine with a one-time device registration (`sqai login`). `SQAI_API_KEY` covers API/headless mode. Larger entitlements (more machines, private deployments) are platform plans; see [sqai.com](https://sqai.com).

## What needs a login, and what doesn't?

- **No login:** `initialize`, `tools/list` — the full tool list, descriptions, and Zod schemas — plus `unknown_tool` answers (naming the valid tools is discovery, not execution). Zero environment is a valid configuration.
- **Login required:** every actual tool execution — all three tools, both `queryData` kinds, **local CSV reads included**. One `sqai login` per machine; fully offline thereafter.

## Does introspection need credentials or the runtime?

Neither. `tools/list` is served from the tool objects built in-process at startup — no device key is touched, no sources are connected, no runtime is provisioned. Sources connect lazily on the first tool call, and the managed runtime is provisioned on first computation use.

## Where does the runtime come from? Is it open source?

The MCP server, the AI-SDK tools, and the product SDK are open source in this repo. The **computation plane's runtime is closed**: SQAI is built on the Algenta deterministic execution engine, and on first use the SDK downloads a signed, platform-specific runtime bundle, verifies it against the embedded trust anchor (fail-closed on any mismatch), and caches it locally. The engine source is not public; what you can audit is the entire provisioning and verification path in [`packages/sdk/src/runtime/`](https://github.com/thyn-ai/sqai-mcp/tree/main/packages/sdk/src/runtime).

## I'm logged in — does my data leave my machine?

No. Sources are paths, URLs, or row arrays **you** configure; queries execute locally against them. Licensing moves a signed token, never your data. There is no hosted inference in the execution path — the model you use is your MCP host's, and SQAI only ever returns query results and plans to it.

## Is Windows supported?

The server and SDKs run anywhere **Node.js ≥ 22.12** runs, Windows included, and the runtime cache path is handled per-OS. The managed runtime bundle is platform-specific and verification is fail-closed: if no signed bundle matches your platform, provisioning stops with a structured error rather than running anything unverified. macOS and Linux are the primary tested platforms — check `sqai doctor` on your machine and [open an issue](https://github.com/thyn-ai/sqai-mcp/issues) if your platform isn't served.

## Why does a *local CSV read* need a login?

By design: the license covers **execution**, not the data path. One uniform gate keeps every tool — query or computation, local or remote source — behind the same free device registration, so behavior is identical no matter where the bytes live. Without it you get a structured `login_required` error, never a crash and never a silent fallback.

## How do I report a bug?

- Ordinary bug → [GitHub Issues](https://github.com/thyn-ai/sqai-mcp/issues) with the versions from `npm ls -g @thyn-ai/sqai-mcp @thyn-ai/sqai` and a minimal repro, or the shared front door [thyn-ai/feedback](https://github.com/thyn-ai/feedback).
- Security issue → **never** a public issue; see [Security](Security).
