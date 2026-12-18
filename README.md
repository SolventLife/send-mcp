# Send MCP
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-solventlife-send-mcp-a6decc7a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-solventlife-send-mcp-a6decc7a)


Cold email infrastructure for Claude. Buy sending domains and mailboxes, connect them to your own Claude over the Model Context Protocol, and let Claude send the outreach you approve, read replies and handle opt-outs.

- Website: https://send-mcp.com
- MCP endpoint (remote, streamable HTTP): `https://api.send-mcp.com/mcp`
- Auth: a Send MCP API key (`smcp_live_…`), created in the portal
- Operator: Solvent Global Inc

This repository holds the public listing for the hosted Send MCP server (`server.json` for the [official MCP Registry](https://registry.modelcontextprotocol.io)). The server itself is hosted; there is nothing to install or run.

## What it does

1. Buy domains and mailboxes in the [Send MCP portal](https://send-mcp.com). Mailboxes are $3 per month, with a minimum of five on one domain. DNS, SPF, DKIM and DMARC are set up for you.
2. Warm new mailboxes up in your own tool (for example Instantly) for at least 14 days before cold email.
3. Add Send MCP to Claude and ask it to write and send outreach. Replies, follow-ups and opt-outs flow back.

## Tools

| Tool | What it does |
|---|---|
| `smcp_list_mailboxes` | List your mailboxes, their sending capacity and the account's approval mode |
| `smcp_order_mailboxes` | Prepare a mailbox and domain order for you to pay for in the portal |
| `smcp_send_email` | Queue emails you approve, from a sender attested in the portal |
| `smcp_list_sent_emails` | Check the status of queued and sent emails |
| `smcp_cancel_scheduled_emails` | Cancel emails that have not gone out yet |
| `smcp_search_inbox_replies` | Search replies that came back to your mailboxes |
| `smcp_reply_to_prospect` | Answer a reply in its thread |
| `smcp_mark_replies_handled` | Mark replies as dealt with |
| `smcp_suppress_contacts` | Suppress contacts who opt out |

## Connect

Create an API key in the portal; its "Connect to Claude" page gives these pre-filled.

**Claude (claude.ai, desktop and mobile):** Customize → Connectors → Add custom connector, paste the Claude link from the portal (the MCP URL plus your key) and choose "No sign in".

**Claude Code:**

```bash
claude mcp add --transport http --scope user send-mcp https://api.send-mcp.com/mcp --header "Authorization: Bearer <YOUR_API_KEY>"
```

**Cursor and other MCP clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "send-mcp": {
      "url": "https://api.send-mcp.com/mcp",
      "headers": { "Authorization": "Bearer <YOUR_API_KEY>" }
    }
  }
}
```

## Rules that apply to every send

- Every email goes out under a real person or team the customer attests to in the portal. Senders cannot be added through MCP.
- Relevant one-to-one B2B outreach only. Purchased or scraped lists are prohibited.
- Every email identifies the sender and carries a working opt-out; opt-outs are suppressed automatically.
- Sending pauses when bounce or complaint rates climb.

See the [Acceptable Use Policy](https://send-mcp.com/legal/acceptable-use) and [Terms](https://send-mcp.com/legal/terms).

## Guides

- [Claude for cold email: complete setup guide](https://send-mcp.com/blog/claude-cold-email-setup-guide)
- [How to connect Claude to email: 6 ways compared](https://send-mcp.com/blog/how-to-connect-claude-to-email)
- [Email MCP server comparison: the best MCP servers for sending email](https://send-mcp.com/blog/best-mcp-servers-for-sending-email)
- [How many cold emails per day per domain?](https://send-mcp.com/blog/emails-per-day-per-domain-cold-outreach)
- [SPF, DKIM and DMARC setup for cold email](https://send-mcp.com/blog/spf-dkim-dmarc-setup-for-cold-email)
- [Best cold email providers, ranked](https://send-mcp.com/blog/best-cold-email-providers)
- [All guides](https://send-mcp.com/blog)

Send MCP is independent and not affiliated with, endorsed by or sponsored by Anthropic, PBC. Claude is a trademark of Anthropic, PBC.
