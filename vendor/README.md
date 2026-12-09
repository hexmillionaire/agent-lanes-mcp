# Shared engine snapshot

Unmodified MIT-licensed Agent Lanes 0.4.3 core and data-only template reader. Vendoring keeps each package independently installable.

- agent-lanes.mjs: https://github.com/hexmillionaire/Agent-Lanes/blob/1b68bef3466cee1e32ea1d1d2d890133c4c5f995/src/core.mjs
  - SHA-256 of canonical LF UTF-8: `46b9ec39855f576fb2a7f8a031ccb17a1c3aefe089c9a37cf7d15184a5f6231b`
- templates.mjs: https://github.com/hexmillionaire/Agent-Lanes/blob/1b68bef3466cee1e32ea1d1d2d890133c4c5f995/src/templates.mjs
  - SHA-256 of canonical LF UTF-8: `6a03bdc071289b90498376b8a3f16b435d698e134c1d4fa61341696938e46881`

Run `npm run test:vendor` to verify both recorded files and version. Update both files and source.json together, then run integration tests. MCP exposes exactly four read-only tools and never invokes engine writing functions.
