# Changelog

## Unreleased

- Add a Dependabot configuration so the pinned GitHub Actions and the npm lockfile receive update PRs.

## 0.4.3 — 2026-12-09

- Update the vendored Agent Lanes core to 0.4.3. `vendor/source.json` and `vendor/README.md` now record the upstream commit SHA instead of a tag, which could be moved.
- `server.json` matches the package version again; it had stayed at 0.4.1.
- On a Node.js older than 24.8.0 the CLI now stops with a short message naming the required and the running version and how to update, instead of a syntax or import error. The entry file `bin/agent-lanes-mcp.mjs` is a small guard that loads `bin/agent-lanes-mcp-cli.mjs` after the check.
- Security: the lockfile moves `cross-spawn` to 7.1.2 (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f: Windows command and argument injection, reached through the MCP SDK) and the dev-only `ws` to 8.23.1 (GHSA-37g9-w4hg-h9qr). Fresh installs of the published package already resolved the patched `cross-spawn`; this clears the repository and CI.
- Releases publish from `.github/workflows/publish.yml` on a version tag, using npm trusted publishing (OIDC, no stored token) with a provenance attestation.

## 0.4.2

- Pin scopes read by task listing before returning, closing the gap for tasks created after server startup that were widened before their first audit.
- Bound retained pins to 200 distinct task IDs per repository without forgetting deleted IDs; existing pinned tasks remain auditable at the limit.
- Update the SDK to 1.32.2, Zod to 4.6.7, Inspector to 2.13.0 and compatible transitive dependencies past the October advisories. Production and full dependency audits report zero known advisories.
- Extend CI to Node 26 LTS on Linux, Windows and macOS while retaining Node 24 and the minimum 24.8 compatibility check.

- Refresh the Agent Lanes 0.4.2 core and template snapshot: deny patterns also match case-folded, NFC-normalised paths; local audits ignore the global Git excludes file and report entries hidden by repository ignore rules in a new `ignored` field; `parseRawDiff` is exported. `check_scope` output carries `ignored`.
- Security: `check_scope` and `get_handoff` audit against the task scope (allow, deny, base) pinned when this server first read the task, at startup for existing tasks. A model could previously widen its own `allow` list by editing `.agent-lanes/<id>.json` with an ordinary file write, then ask `check_scope` to confirm it stayed in scope; the audit filters `.agent-lanes/` out of the change list, so nothing showed. Reports now carry `scopeChanged`, and handoffs start with a `SCOPE CHANGED` notice when the on-disk scope has drifted.
- The dogfood policy denies `.github/workflows/**`, and the scope workflow pins the Agent Lanes action to the 0.4.1 release commit.

## 0.4.1

- Update the vendored Agent Lanes core to 0.4.1: deny patterns now also match hidden files and directories.
- Add `--version`; `--help` now prints to stdout with a usage line.
- Add `server.json` and the `mcpName` package field for the official MCP Registry.
- Document `npx` setup for Claude Code, Claude Desktop, Cursor and Codex; add `llms.txt` and npm `homepage`/`bugs` metadata.

## 0.4.0

- Emit genuine JSON Schema 2020-12 discovery contracts from the same Zod definitions as SDK validation.
- Capture real stdio discovery and strictly validate output schemas/responses without changing the four read-only tools.
- Print a tested VS Code servers/stdio configuration; retain Claude and Codex formats.
- Refresh the shared two-module 0.4.0 engine snapshot with recorded source hashes.


## 0.3.0

- Add validated structured results alongside existing text results; keep exactly four read-only tools.
- Add optional task pagination, public-field filtering, safe errors, cancellation, and bounded request/response sizes.
- Verify every saved Git base in doctor and exercise a real scope call.
- Load the SDK only for protocol/doctor execution; update development-only Inspector to 2.10.1.
- Update the shared engine to 0.3.0 and verify its version and hash in CI.

## 0.2.0

- Absolute-path Claude JSON/Codex TOML output without editing installed clients.
- Doctor verifies repository/task data and a real stdio handshake.
- Pinned official Inspector strict discovery and all-four-tool CI smoke checks.
- Agent Lanes 0.2.0 engine, shared quickstart, and feedback templates.
- All four MCP tools remain read-only.

## 0.1.0

- Official SDK stdio server with four read-only task tools.
- Explicit repository allowlist and validated task IDs.
- Claude and Codex configuration examples.
- Official client contract and real stdio integration tests.
