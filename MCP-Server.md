# MCP Server

`@thyn-ai/sqai-mcp` serves the three governed SQAI tools to any MCP host over **stdio**. Server source: [`packages/mcp/src/server.ts`](https://github.com/thyn-ai/sqai-mcp/blob/main/packages/mcp/src/server.ts). Registry entry: [`io.github.thyn-ai/sqai`](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.thyn-ai/sqai) on the Official MCP Registry.

The tool surface is **read, not forked**: every advertised description, Zod v4 input schema, and execute function comes straight off the tool objects built by `createSqaiTools` in [`@thyn-ai/sqai-ai-sdk`](https://www.npmjs.com/package/@thyn-ai/sqai-ai-sdk). One source of truth, projected to MCP — the served descriptions get exactly one addition, the uniform gate disclosure.

## Transport & protocol

- Newline-delimited **JSON-RPC 2.0** on stdio via the official `@modelcontextprotocol/sdk`.
- **Never-throw semantics end to end**: the SQAI tools return structured errors instead of throwing, and every MCP-level failure (unknown tool, invalid arguments, missing login, unexpected throw) maps to a structured `isError` result — the server process never crashes on input.
- Sources connect **lazily** on the first tool call, not at startup.

## The three tools

| Tool | What it does |
| --- | --- |
| `listSources` | **Discovery**: connected sources with exact field names, types, and allowed operations; computation-catalog search; per-module function signatures. |
| `queryData` | One deterministic, read-only request — `kind: "query"` (aggregations, grouping, filtering over connected sources) or `kind: "computation"` (math over arrays; simulation modules require a seed). Large results truncate for context and stay retrievable via `result_id`. |
| `explainQuery` | **Dry-run** a `queryData` request: the resolved plan, `plan_hash`, confidence, and validation without executing; or a computation-signature check with a preview `invocation_hash`. |

## Annotations

All three carry the same four hints:

| readOnly | destructive | idempotent | openWorld | Why |
| --- | --- | --- | --- | --- |
| ✅ | ❌ | ✅ | ❌ | Read-only by design (no write path exists); deterministic — repeated calls with the same input return the same output, and `queryData` *proves* it with `plan_hash` / `invocation_hash`; they operate over explicitly connected sources, not the open world |

## The uniform license gate

Every `tools/call` for a registered tool runs `ensureLocalLoginKey` from `@thyn-ai/sqai` — verbatim the device-login check the computation plane runs before provisioning its managed runtime. With no login and no `SQAI_API_KEY`, all three tools return the identical structured `login_required` payload the computation plane serializes — **byte-for-byte**, so behavior is indistinguishable between SDK and MCP. The gate runs **before argument validation**: a scrubbed environment yields `login_required`, never `invalid_arguments`.

Unknown-tool answers stay **credential-free** — naming the valid tools is discovery, not execution.

## Error model

Errors are structured JSON payloads, and domain outcomes are normal results the model can reason about, not failures:

```json
{ "status": "error", "code": "login_required", "message": "…", "retryable": false, "request_id": null }
```

| Code | When |
| --- | --- |
| `login_required` | Any tool execution without a cached device key or `SQAI_API_KEY` (uniform gate; `retryable: false`) |
| `invalid_arguments` | Input fails the tool's Zod schema |
| `unknown_tool` | `tools/call` for an unregistered name — names the valid tools; credential-free |
| `source_connection_failed` | A configured source fails its lazy first connection |
| `invalid_sources_env` | Malformed `SQAI_SOURCES` — fail-fast **at startup**, on stderr; the server never serves a half-valid configuration |

Domain outcomes like `needs_clarification` and `rejected` (policy refusal) come back as ordinary results with their own payloads — the model is expected to act on them, not retry blindly.

## Where next

- Install, login, and client config: [Getting Started](Getting-Started)
- Why the gate is uniform and what the managed runtime is: [Architecture](Architecture)
