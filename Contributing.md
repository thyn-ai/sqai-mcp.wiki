# Contributing

Contributions are welcome — bug reports first, code by arrangement. The honest model up front: **this repo is a mirror.** The canonical SQAI source lives in a private monorepo; accepted changes are applied there and the mirror syncs them out. There is no separate public development branch.

## The fastest useful contributions

| You want to… | Do this |
| --- | --- |
| Report a bug | [Open an issue](https://github.com/thyn-ai/sqai-mcp/issues) with the output of `npm ls -g @thyn-ai/sqai-mcp @thyn-ai/sqai`, your Node version (≥ 22.12), platform, and a minimal repro |
| Report a docs/wiki error | Same tracker — say which page and quote the wrong line |
| Request a capability | Open an issue describing the tool or contract addition you want; accepted requests are implemented in the private source and flow out with the next mirror sync + release |
| Fix code | Open an issue **first** and say you're working on it — the source of truth is private, so maintainers port accepted diffs and the sync republishes them here |

## Pull requests

1. Open the issue, agree the change.
2. Title your PR `[sqai-mcp] <Title>` (the house convention: `[<package_name>] <Title>`), one concern per PR, [Conventional Commits](https://www.conventionalcommits.org/) for messages.
3. A maintainer ports the accepted diff to the private source; the next mirror sync brings it back with you credited in the PR thread.

Please don't hand-edit the `server.json` version pin — it's bumped by the release train (see [Versioning & Releases](Versioning-and-Releases)).

## Running from source

```bash
git clone https://github.com/thyn-ai/sqai-mcp
cd sqai-mcp/packages/mcp
npm ci
npm test          # vitest — unit + end-to-end suites
npm run lint      # tsc --noEmit
npm run build     # tsup
```

The test suite pins the wire behavior: the `login_required` payload byte-for-byte, `unknown_tool` staying credential-free, the gate running before argument validation. If you change behavior, the tests should say so.

## Ground rules

- Apache-2.0, inbound=outbound per GitHub's Terms of Service §D.6 — no CLA.
- Never-throw semantics are a contract: tool failures are structured results, never process crashes. Keep it that way.
- Determinism is a contract: same intent → same `plan_hash` / `invocation_hash`. No unseeded randomness in execution paths.
- Never commit credentials, license tokens, or runtime bundles.
- Security issues go through the private channels in [Security](Security), never a public PR.

## Wiki etiquette

This wiki is the long-form companion to the README. Keep pages short and task-focused; every command and tool name must match the repo **today** (check against [`packages/`](https://github.com/thyn-ai/sqai-mcp/tree/main/packages) before saving); link absolutely to repo files and relatively between wiki pages; update the [sidebar](_Sidebar) when adding a page.
