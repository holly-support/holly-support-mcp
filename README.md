# Holly Support MCP server

Holly Support is an AI support agent for your existing Fernand or Help Scout help desk. Its MCP server lets an AI assistant such as Claude search and read your live tickets, add internal notes, and propose replies that a person approves in Holly. It can also ask Holly to investigate a conversation across the systems your team has connected.

Documentation: [holly.support/mcp](https://holly.support/mcp)

| | |
| --- | --- |
| Transport | Streamable HTTP, hosted by Holly Support |
| Endpoint | `https://app.holly.support/mcp` |
| Authentication | OAuth with browser sign-in. No API keys. |
| Package | None. This is a remote server, so there is nothing to install or run locally. |
| Help desks | Fernand and Help Scout |

This repository holds the public documentation and the [`server.json`](server.json) registry entry for the hosted server. The server itself runs inside Holly Support.

## Before you connect

- You need a [Holly Support account](https://app.holly.support/register) on a team with Fernand or Help Scout connected.
- A team Admin or Owner turns on MCP under **Settings → your team → MCP access**. That page also shows the server URL and lists every connection, which you can revoke there.

## How authentication works

The server uses the OAuth authorization code flow with PKCE. When your MCP client connects, it opens a browser window where you sign in to Holly Support. Clients identify themselves with a client ID metadata document or through dynamic client registration, so you never paste a token or client secret.

On the consent screen you confirm the team and help desk account and choose what the connection may do: read conversations, add internal notes, propose replies, delegate investigations, or diagnose past-ticket search. For Help Scout you also pick the inboxes it can reach. Fernand access covers the whole account. Every tool call is checked against those choices.

Customer replies are never sent from the MCP client. A proposed reply returns an approval link, and a person reviews and approves it in Holly before it is sent. Revoking a connection, or turning MCP off for the team, stops its access.

## Tools

| Tool | What it does |
| --- | --- |
| `search_conversations` | Search one page of up to 25 live tickets in the connected help desk, using that help desk's search syntax. |
| `get_conversation` | Read a conversation's customer messages, agent replies, internal notes, and status, with truncation indicators. |
| `add_note` | Add an internal note to a conversation. It never sends anything to the customer. |
| `propose_reply` | Prepare an exact customer reply that a person must approve in Holly before it is sent. |
| `start_investigation` | Ask Holly to investigate a conversation using its connected systems. The investigation can read, record findings, and propose a reply, but cannot send messages or make external changes. |
| `get_investigation` | Get an investigation's progress, findings, evidence, open questions, and reply previews. |
| `cancel_investigation` | Stop an investigation started through this connection and invalidate its unapproved reply proposals. |
| `get_investigation_search_diagnostics` | Show the redacted past-ticket search queries and ticket IDs recorded for a Fernand investigation. |

The server also exposes one resource, `holly://access`, which describes the team, help desk connection, inbox boundary, and permissions approved for the connection.

## Install in Claude Desktop

Claude Desktop adds remote servers as custom connectors rather than through its JSON config file.

1. Open **Customize → Connectors → Add custom connector**. In a Team or Enterprise organization, an Owner first adds it under **Organization settings → Connectors**.
2. Name it **Holly Support** and paste this URL:

   ```text
   https://app.holly.support/mcp
   ```

3. Leave the advanced OAuth fields empty, then select Connect and sign in to Holly Support in your browser.

The connector also works in Claude on the web, because Claude connects to the server from Anthropic's infrastructure.

## Install in VS Code

Add this to `.vscode/mcp.json` in your workspace, or run **MCP: Open User Configuration** to add it for every workspace. Start the server from the file, then sign in when VS Code asks.

```json
{
  "servers": {
    "holly-support": {
      "type": "http",
      "url": "https://app.holly.support/mcp"
    }
  }
}
```

## Cursor

Cursor isn't supported yet. Cursor registers with an OAuth callback that uses a custom `cursor://` URL scheme, and Holly Support only accepts HTTPS and loopback callbacks. Cursor instructions will be added here once sign-in from Cursor works.

## Questions

Email [hello@holly.support](mailto:hello@holly.support?subject=Holly%20Support%20MCP).

## License

The contents of this repository are available under the [MIT License](LICENSE). Holly Support is a product of Marginalia Ventures LLC.
