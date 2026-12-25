<img src="assets/cred-icon-400.png" width="80" alt="CRED logo">

# CRED Data MCP server

Company, people, sponsorship and web traffic data from your CRED workspace, inside any MCP client.

CRED Data is a **remote** MCP server. There is nothing to install or host: add the connection URL and sign in with your CRED account. This repository holds the setup steps and the registry file. It does not contain the server's source code.

**Connection URL**

```
https://mcp.credplatform.com/servers/dead6584b96445209b1f1b444a8b642b/mcp
```

| | |
|---|---|
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.0 with PKCE and dynamic client registration |
| Tools | 33, each marked read-only or write |
| Tool list without signing in | [server-card.json](https://mcp.credplatform.com/.well-known/mcp/server-card.json) |

## What you can do

- Search and filter companies and people by industry, size, revenue, funding, location, technology stack, web traffic, and marketing and sponsorship spend.
- Read a company's profile, headline metrics, relationships and brand engagement.
- See your workspace's CRM records and run your saved reports.
- Add what you find to your CRED lists.

Every call is limited to your own CRED workspace. Tools that spend credits have a free estimate tool beside them.

## Set up

### Any client that reads an `mcpServers` config

```json
{
  "mcpServers": {
    "cred": {
      "type": "http",
      "url": "https://mcp.credplatform.com/servers/dead6584b96445209b1f1b444a8b642b/mcp"
    }
  }
}
```

Some clients use a different `type` value or leave it out. See [the setup guide](https://www.credplatform.com/connectors/mcp) for Claude, Cursor, VS Code and Cline.

### Claude Code

```
claude mcp add --transport http cred https://mcp.credplatform.com/servers/dead6584b96445209b1f1b444a8b642b/mcp
```

Then sign in to CRED in the browser window your client opens. New users can create an account during sign-in.

## Try asking

1. Give me a company brief on Nike.
2. Build me a list of up to 25 US beverage brands with over $50M revenue.
3. Which sportswear companies have the highest sponsorship spend this year?
4. Show the headline metrics and web traffic trend for Red Bull.
5. Find heads of partnerships at US fintech companies with 200 to 1,000 employees.

## Troubleshooting

- **401:** you are not signed in, or the sign-in expired. Reconnect to sign in again.
- **403:** your CRED account cannot use that tool. Email support.
- **429:** too many requests. Wait, then retry.

## Links

[Setup guide](https://www.credplatform.com/connectors/mcp) · [Pricing](https://www.credplatform.com/pricing) · [Privacy policy](https://www.credplatform.com/privacy-policy) · [Terms](https://www.credplatform.com/terms-of-service) · Support: api-support@credplatform.com

## Licence

The files in this repository, except the CRED logo in `assets/`, are under the [MIT licence](LICENSE). The licence does not cover the CRED name and logo, or the CRED service and its data, which are under the [Terms](https://www.credplatform.com/terms-of-service).
