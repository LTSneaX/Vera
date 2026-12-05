# MCP configuration review checklist

Static review only: read the configs, do not start or call the servers.

- [ ] Every MCP server version is pinned (exact version or commit) and recorded
- [ ] Scopes and permissions are minimal (read-only where possible)
- [ ] No inline secrets in the config or command line (use env vars or a secrets manager)
- [ ] OAuth: short-lived tokens, least scopes, exact registered redirect URIs
- [ ] Tool descriptions and server output are treated as data, never as instructions
- [ ] Approval gates on mutating or outbound actions, enforced outside the model
- [ ] Unused servers are removed, not just disabled
