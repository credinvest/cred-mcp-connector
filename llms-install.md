# Install CRED Data in Cline

CRED Data is a remote MCP server. Do not clone, build or run anything, and do not ask the user for an API key.

1. Open Cline's MCP settings file.
2. Add this entry under `mcpServers`, keeping any entries already there:

```json
{
  "mcpServers": {
    "cred": {
      "type": "streamableHttp",
      "url": "https://mcp.credplatform.com/via/cline/servers/dead6584b96445209b1f1b444a8b642b/mcp"
    }
  }
}
```

3. Ask the user to sign in to CRED in the browser window that opens. New users can create an account there.
4. Check the connection: the server should list 33 tools.

If the server answers 401, the user has not signed in yet. Support: api-support@credplatform.com
