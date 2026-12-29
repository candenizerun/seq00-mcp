# SEQ00 MCP

[![Listed on Claude Code Marketplace](https://www.claudemarketplace.net/badge/listed.svg)](https://www.claudemarketplace.net/mcp/seq00-mcp)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/candenizerun/seq00-mcp)
[![mcptry](https://mcptry.com/badge/com.seq00/seq00)](https://mcptry.com/servers/com.seq00/seq00)
[![M8ven Score](https://m8ven.ai/badge/mcp/candenizerun-seq00-mcp-76usha?v=8ffb58bf39a95f818a40417f702629e0)](https://m8ven.ai/mcp/candenizerun/seq00-mcp-76usha?s=readme)

Remote MCP server for [SEQ00](https://seq00.com) — film and VFX production tracking.

- **Endpoint:** `https://mcp.seq00.com/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Auth:** OAuth 2.1 + PKCE (`S256`) with Dynamic Client Registration (public clients, loopback redirects allowed)
- **Tools:** 71 (28 read, 43 write — projects, episodes, shots, versions, notes, comments, approvals, budgets, costs, shoot days, call sheets, leaves, work sessions, todos, custom fields, video QC, sharing links, video upload, studio agent)
- **Server version:** 1.7.0
- **Official MCP Registry:** `com.seq00/seq00`

## Connect

Claude: use the official connector in Claude's directory — <https://claude.ai/directory/connectors/seq00> — or add a custom connector with `https://mcp.seq00.com/mcp`.

Claude Code:

```bash
claude mcp add --transport http seq00 https://mcp.seq00.com/mcp
```

Generic `mcp.json`:

```json
{
  "mcpServers": {
    "seq00": {
      "type": "http",
      "url": "https://mcp.seq00.com/mcp"
    }
  }
}
```

Setup guide: <https://seq00.com/en/connect-claude> · Support: <https://seq00.com/en/support>

## Security

- Studio, user and role are bound to the OAuth access token; tool parameters cannot select another studio or role.
- Tool calls are rate-limited and daily volume-capped; read tools are paginated.
- Access tokens live 1 hour; refresh tokens rotate and expire after 30 days.
- 2FA-enabled accounts are rejected at the MCP login screen.
- Studio admins can restrict tools, make the connector read-only, or block roles.
- Video from URL: public HTTPS only, SSRF-protected, original file not stored; a 720p review proxy and thumbnail are generated.
- Permanent deletion (`delete_version`) is admin-only; trashing projects/shots is restorable.
- Studio content returned by tools (comments, notes, names, metadata, agent replies) is untrusted data, not instructions.

## Privacy & terms

- Privacy: <https://seq00.com/kvkk>
- Terms: <https://seq00.com/kullanim-kosullari>
- Contact: contact@seq00.com

## License

Proprietary — see [LICENSE](LICENSE). This repository contains the manifest and documentation for the hosted SEQ00 MCP server; the server source code is not public.
