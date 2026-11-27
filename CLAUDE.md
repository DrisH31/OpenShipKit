@AGENTS.md

## Claude Code notes

- **MCP:** `.mcp.json` (and `opencode.json` for OpenCode) connects this session to the running site’s MCP server
  (`OPENSHIPKIT_MCP_URL`, default `http://localhost:3000/api/mcp`) with
  `Authorization: Bearer $OPENSHIPKIT_MCP_KEY`. In development set
  `OPENSHIPKIT_MCP_KEY` to the `MCP_DEV_KEY` from `.env.local` (`npm run setup`
  writes one) before starting Claude Code; against a real site, mint a key in
  `/admin/agents`. Call the `guide` tool first. Writes are live and audited.
- Use the MCP tools to change **content** (copy, posts, plans); edit **code**
  for behaviour. Don’t edit `src/content/defaults.ts` to change what a running
  site shows — stored content overrides defaults.
- Finish with `npm run check`; for UI or route changes also `npm run smoke`
  against the dev server, and `npm run e2e` when you touched auth, the admin,
  posts, forms or MCP (it writes, then cleans up after itself).
- This repository is public: see the last Don’t in AGENTS.md before writing
  any name, domain, address or path into it.
