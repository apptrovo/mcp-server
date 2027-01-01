# AppTrovo MCP server for sellers

Manage your [AppTrovo](https://apptrovo.com) products from Claude, ChatGPT, Cursor or VS Code: create listings, upload files, ship updates, change prices and check your sales by asking in plain language.

```
https://apptrovo.com/mcp/author
```

This is a hosted server (Streamable HTTP), so there is nothing to install. This repository holds its documentation and registry entry, not the server's source code. You need an AppTrovo author account.

> Looking for the AI features of an app you bought? Each app has its own MCP server on your own domain. See that app's documentation.

## Connect

Clients that support OAuth only need the URL. They open an AppTrovo page where you sign in and press **Allow**.

### Claude (claude.ai and Claude Desktop)

Open **Settings → Connectors**, choose **Add custom connector**, paste the URL, then click **Connect**.

### Claude Code

```bash
claude mcp add --transport http apptrovo https://apptrovo.com/mcp/author
```

Then run `/mcp` and choose **Authenticate**.

### ChatGPT

In a plan or workspace that allows custom MCP connectors, add a connector with the URL and choose OAuth.

### Cursor

`~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "apptrovo": { "url": "https://apptrovo.com/mcp/author" }
  }
}
```

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json`:

```json
{
  "servers": {
    "apptrovo": { "type": "http", "url": "https://apptrovo.com/mcp/author" }
  }
}
```

### Clients without OAuth

Create a token under **Author → API Tokens**, tick **Allow AI assistant (MCP)**, and send it as a header:

```
Authorization: Bearer YOUR_TOKEN
```

Treat the token like a password. Never commit it or ship it inside a product.

## Try asking

- "How did my products sell in the last 30 days?"
- "Create a draft for the app in this folder and tell me what is still missing."
- "Ship version 2.1.0 from ./dist/app-2.1.0.zip. Changelog: recurring invoices."
- "Show me the open bug reports for my app."

## Tools

| Tool | What it does | Goes live |
|---|---|---|
| `list-my-products` | Your products and their status | Read only |
| `get-product` | One product: listing, files, review status, what is missing | Read only |
| `get-listing-options` | Categories, product types and attributes | Read only |
| `get-sales-summary` | Sales, earnings and balances | Read only |
| `list-feedback` | Bug reports and feature requests from your customers | Read only |
| `create-product-draft` | New listing as a private draft | No, stays a draft |
| `update-product-draft` | Edit a draft or a product sent back for revision | No, stays a draft |
| `request-asset-upload` | Upload link for the main file, images or description | Images and files stay in the draft. A description for an approved product goes live **immediately** |
| `submit-for-review` | Submit a draft | After a reviewer approves |
| `prepare-version-update` | New version, optionally with listing changes | After a reviewer approves |
| `update-listing` | Description, summary, SEO text and demo URL | **Immediately** |
| `update-price` | Prices, Community edition and support period | **Immediately** |
| `update-feedback` | Status and note of a customer report. Resolving it emails the customer | **Immediately** |
| `create-test-license` | Free license key for your demo or a local test copy | Only you see it |

Two ready-made prompts, `publish-new-product` and `ship-update`, appear as slash commands in many clients.

## Safety

- The assistant only reaches your own products.
- It can't issue refunds, request payouts or delete products.
- New products and new versions always wait for a human reviewer.
- It is instructed to confirm with you before it submits, ships or changes a price.
- Upload links work once and expire after 30 minutes.
- To cut access, open **Author → API Tokens** and press **Disconnect**.
- Limits: 120 requests and 30 uploads per minute.

## Help

- [Help center](https://apptrovo.com/help)
- support@apptrovo.com, also for security problems. Please don't open a public issue for those.

## License

[MIT](LICENSE) for the contents of this repository. It does not cover the AppTrovo marketplace or the products sold on it.
