# Architecture

How the public repo relates to the private product, where the open/closed boundary sits, and how licensing works.

## The mirror model

**This repo is a mirror.** The canonical SQAI source lives in a private monorepo; `thyn-ai/sqai-mcp` is the allowlisted MCP-facing slice, synced out on every change. What the allowlist admits:

- [`packages/ai-sdk`](https://github.com/thyn-ai/sqai-mcp/tree/main/packages/ai-sdk) — `@thyn-ai/sqai-ai-sdk`: the three Vercel AI SDK 7 tools (schemas, descriptions, execute functions)
- [`packages/sdk`](https://github.com/thyn-ai/sqai-mcp/tree/main/packages/sdk) — `@thyn-ai/sqai`: the product SDK — query plane, computation plane, contract data, runtime provisioning/verification
- [`packages/mcp`](https://github.com/thyn-ai/sqai-mcp/tree/main/packages/mcp) — `@thyn-ai/sqai-mcp`: the stdio MCP server and its tests
- Registry/packaging metadata (`server.json`, `glama.json`), `LICENSE` (Apache-2.0), `NOTICE`

The top-level `README.md` is synced verbatim from the monorepo, so it references siblings that are **not** in this slice (`packages/cli`, `packages/python-sdk`, `contracts/`, `docs/`, `SECURITY.md`). Those paths exist in the private source; this mirror carries the three packages above and nothing else. Edits flow **private → public** (see [Contributing](Contributing)).

## Open tools, signed closed runtime

| Open, Apache-2.0 (this repo) | Closed / separately licensed |
| --- | --- |
| The MCP server, the AI-SDK tools, the product SDK | The Algenta engine — the deterministic execution substrate |
| The capability contract data the tools validate against | The signed managed runtime bundle the computation plane provisions |
| Runtime *provisioning and verification* logic | License issuance (the platform control plane) |

Two execution planes, two localities:

- **Query plane** — in-process, no daemon: connect / resolve / query / verify / ask over explicitly connected sources, with policy allow-lists (sources, fields, functions) the model can never override.
- **Computation plane** — on first use, the SDK provisions a **signed managed runtime bundle** per platform: the bundle manifest is verified against the embedded trust anchor and must match the current OS/arch (`darwin-arm64`, `linux-x64`, …) or provisioning fails closed with `bundle_platform_mismatch`. Verified bundles cache under the per-OS user cache dir (`~/Library/Caches` on macOS, `XDG_CACHE_HOME`/`~/.cache` on Linux, `%LOCALAPPDATA%` on Windows) — managed with `sqai runtime install/verify/status/stop`.

As the repo `NOTICE` states: SQAI is built on the Algenta engine and consumes the published `algenta-sdk` (npm) and `algenta-core` (PyPI) packages — the engine itself is closed and separately licensed. The engine source is not public, here or anywhere.

## Determinism as a contract

`plan_hash`, `intent_signature`, and `invocation_hash` are cross-language-pinned: the TypeScript and Python surfaces produce identical values for identical intents ("deterministic within the declared execution scope"). That is why all three tools can honestly carry `idempotentHint: true` — the hashes are checkable, not aspirational.

## Licensing & the login flow

Licensing runs on the **shared platform** (accounts portal + control plane), the same substrate the other Algenta-family products use. `sqai login` (from `@thyn-ai/sqai-cli`) performs **device registration** on the **free community plan** — free on 1 machine — and caches the device key locally. Every tool execution then runs `ensureLocalLoginKey` against that cache (or `SQAI_API_KEY` in API/headless mode): **fully offline thereafter**, and licensing moves a signed token, never your data. Without either credential, every tool call — local CSV reads included — returns the structured `login_required` error by design.

## The licensing model, in one sentence

Introspection (`initialize`/`tools/list`) needs no credentials; executing tools requires a free community login (`sqai login` / device registration) — fully offline thereafter.

## Where next

- [Security](Security) — credential handling and bundle verification
- [Versioning & Releases](Versioning-and-Releases) — tags, npm, and the registry pins
