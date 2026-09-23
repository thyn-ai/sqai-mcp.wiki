# Versioning & Releases

Current line: **0.1.x** — all published packages move in lockstep at **0.1.18**: `@thyn-ai/sqai-mcp`, `@thyn-ai/sqai`, `@thyn-ai/sqai-ai-sdk`, `@thyn-ai/sqai-cli` (npm) and `io.github.thyn-ai/sqai` (Official MCP Registry). SemVer applies: patch for fixes, minor for backward-compatible additions, major for breaking contract changes — announced in advance.

## The release train

Releases are cut from the **private monorepo**: a maintainer tags `sqai-vX.Y.Z`, and the train bumps every package version in lockstep, runs the parity and MCP test suites, publishes the npm packages, updates the registry entry, and republishes this mirror. One tag, one version, every artifact.

The version pins in this repo, all bumped by the train:

| File | What it pins |
| --- | --- |
| [`packages/mcp/package.json`](https://github.com/thyn-ai/sqai-mcp/blob/main/packages/mcp/package.json) (+ `sdk`, `ai-sdk`) | The npm package versions (`0.1.18`) — the server reads its own `package.json` at startup ([`src/version.ts`](https://github.com/thyn-ai/sqai-mcp/blob/main/packages/mcp/src/version.ts)), so the `initialize` handshake can never drift from the released artifact |
| [`server.json`](https://github.com/thyn-ai/sqai-mcp/blob/main/server.json) | The MCP Registry version + the `@thyn-ai/sqai-mcp` npm pin |

The mirror carries **no git tags and no GitHub Releases** — the `sqai-v*` tags live in the private source repo; the published artifacts are the release.

## The registry / Glama pin-bump rule

Glama's TDQS grades **the pinned version** of the server it inspects — a stale pin means the grade (and what users install) lags the code. The rule: **`server.json` is bumped in the same release commit as the package versions, every release, never by hand between releases.** That file is also what the Official MCP Registry serves for `io.github.thyn-ai/sqai`, so one bump keeps both registries honest.

Where things publish:

| Destination | Name | Cadence |
| --- | --- | --- |
| npm | [`@thyn-ai/sqai-mcp`](https://www.npmjs.com/package/@thyn-ai/sqai-mcp) · [`@thyn-ai/sqai`](https://www.npmjs.com/package/@thyn-ai/sqai) · [`@thyn-ai/sqai-ai-sdk`](https://www.npmjs.com/package/@thyn-ai/sqai-ai-sdk) · [`@thyn-ai/sqai-cli`](https://www.npmjs.com/package/@thyn-ai/sqai-cli) | Every release, lockstep |
| Official MCP Registry | [`io.github.thyn-ai/sqai`](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.thyn-ai/sqai) | Every release (from `server.json`) |
| Glama | `io.github.thyn-ai/sqai` | Inspects the pinned registry entry |
| Managed runtime bundles | Fetched by the SDK on first computation use (`sqai runtime status` to inspect) | Runtime channel, independent of the package train |

Package versions and the runtime-bundle version are deliberately separate trains: the SDK pins the contract, and the bundle manifest carries its own `runtime_bundle_version` verified at provisioning time.

## Verifying what you installed

- Check versions: `npm ls -g @thyn-ai/sqai-mcp` should match `packages/mcp/package.json` in this repo; the server reports the same version from `initialize`.
- The managed runtime verifies itself for you, fail-closed — signature + platform match against the embedded trust anchor; re-check any time with `sqai runtime verify`. Details: [Security → The signed-runtime trust model](Security#the-signed-runtime-trust-model).

## Related

- [Architecture](Architecture) — the mirror model and the two execution planes
- [Security](Security) — credential handling and bundle verification
