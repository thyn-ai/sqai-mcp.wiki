# Security

If you remember one line: **never report security problems in public issues, PRs, or discussions.**

## Reporting a vulnerability

Report privately through either channel:

1. **GitHub Security Advisories** (preferred) — this repo's **Security → Report a vulnerability** tab.
2. **Email** — `security@algenta.ai` (the shared security contact for all Algenta-family products).

Include where possible: impact description, the affected component (MCP server, AI-SDK tools, product SDK, runtime provisioning), reproduction steps or PoC, and the package versions tested. What to expect: acknowledgement within 3 business days, initial assessment and severity triage within 7, regular updates, coordinated disclosure with a published advisory once a fix is available, and credit (unless you prefer anonymity).

## Scope

**In scope** — this repository's own code:

- The MCP server (`packages/mcp`) — request handling, the uniform gate, error mapping
- The AI-SDK tools and product SDK — schema validation, policy allow-lists, source handling
- Runtime provisioning and bundle verification (`packages/sdk/src/runtime/`)
- Insecure defaults in any package

**Out of scope for this repository** (redirect privately to `security@algenta.ai`):

- The closed Algenta engine and the signed runtime bundles themselves
- The accounts portal, license issuance, and control-plane infrastructure

## Credential handling

- **Keys are lazy, per call — never at startup.** `sqai-mcp` boots with zero credentials read: introspection needs none, and the device key (or `SQAI_API_KEY`) is checked **per tool call** by the uniform gate. Sources connect lazily on the first call; the runtime is provisioned on first computation use.
- **The gate never falls back.** No cached key and no `SQAI_API_KEY` means a structured `login_required` error — local CSV reads included — never a silent downgrade to unlicensed execution.
- **Licensing moves a signed token, never your data.** The login artifact is a device credential; query data and sources never transit the licensing path.
- **Secrets stay out of configs you share.** The only secret the client config can hold is `SQAI_API_KEY`, and it's optional — the device key lives in the CLI's local cache, not in `mcpServers` JSON.

## The signed-runtime trust model

The computation plane executes inside a **signed managed runtime bundle**, provisioned per platform on first use:

1. the bundle's manifest and signature are verified against the SDK's **embedded trust anchor**;
2. the bundle's declared platform must match the current OS/arch exactly — a mismatch fails closed with `bundle_platform_mismatch`;
3. verified bundles cache under the per-OS user cache dir and are re-verifiable any time with `sqai runtime verify`.

Verification is fail-closed throughout: any signature, hash, or platform mismatch stops provisioning rather than executing unverified code. The full path is auditable in [`packages/sdk/src/runtime/`](https://github.com/thyn-ai/sqai-mcp/tree/main/packages/sdk/src/runtime).

## Reporting cheatsheet

- Security vulnerability → private advisory or `security@algenta.ai` (**never** a public issue)
- Ordinary bug → [GitHub Issues](https://github.com/thyn-ai/sqai-mcp/issues)
- Everything else → [docs.sqai.com](https://docs.sqai.com)
