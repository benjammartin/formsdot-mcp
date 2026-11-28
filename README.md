# forms. MCP server

Remote [Model Context Protocol](https://modelcontextprotocol.io/) server for [forms.](https://formsdot.com), a service that fills official U.S. government forms from a short conversation in ChatGPT, Claude, or any MCP client.

This repository holds only the public server metadata and setup instructions. It does not contain the forms. product source code. The hosted service itself is proprietary.

- **Homepage:** [https://formsdot.com](https://formsdot.com)
- **Official MCP Registry name:** `io.github.benjammartin/forms` (v0.1.0, active)
- **MCP server URL:** `https://app.formsdot.com/mcp`
- **Transport:** Streamable HTTP (JSON-RPC over `POST`)
- **Authentication:** none. The endpoint answers `initialize`, `tools/list` and `list_forms` without a token. Payment, when the user chooses to download a filled PDF, happens on a private review page — never in the chat.

## What it does

forms. uses the official PDF, writes each answer to the right field, asks instead of guessing when something is missing, checks formats, and returns a private review link. The user checks every page, pays $4.90 only if the form is right, then downloads, prints, signs by hand and files the form themselves. There is no subscription. Government fees are paid separately to the agency. forms. is not a law firm, is not affiliated with any agency, and does not file forms for the user.

## Tools

Verified with a live `tools/list` call on 28 November 2026.

| Tool | Arguments | What it does |
| --- | --- | --- |
| `list_forms` | `query` (optional) | Lists the official U.S. forms forms. can fill now, with what each one is for. Pass a form number (`W-9`) or a few words (`passport renewal`) to narrow it. |
| `get_form` | `form` (required) | Returns every question needed to fill one form, grouped by section in the form's order, with answer types, choices, help and `only_if` conditions. |
| `fill_form` | `form`, `answers` (required) | Fills the official PDF and returns a private review URL. Answers are keyed by the question keys from `get_form`. Dates as `YYYY-MM-DD`, yes/no as `true`/`false`. |

The server never asks for a payment card in the chat and never collects a signature. The person signs the printed PDF by hand.

## Forms the server can fill today

Verified with a live `list_forms` call on 28 November 2026. More forms are listed as coming on the website.

| Form | Agency | Title |
| --- | --- | --- |
| W-9 | IRS | Request for Taxpayer Identification Number and Certification |
| W-4 | IRS | Employee's Withholding Certificate |
| 1040 | IRS | U.S. Individual Income Tax Return (2025) |
| DS-82 | U.S. Department of State | U.S. Passport Renewal Application |
| 4868 | IRS | Application for Automatic Extension of Time To File |
| 8821 | IRS | Tax Information Authorization |
| 8822 | IRS | Change of Address |
| SS-4 | IRS | Application for Employer Identification Number |
| W-7 | IRS | Application for IRS Individual Taxpayer Identification Number |
| AR-11 | USCIS | Alien’s Change of Address Card |

Price reported by the server: $4.90 per form, paid only after the filled PDF has been reviewed. Preview is free.

## Install (remote)

There is no local package to install. Point your client at the public URL.

### Claude Desktop

Add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "forms": {
      "url": "https://app.formsdot.com/mcp"
    }
  }
}
```

On [claude.ai](https://claude.ai), you can also add it as a custom connector: Settings → Connectors → Add custom connector, name `forms.`, URL `https://app.formsdot.com/mcp`.

### Claude Code

```bash
claude mcp add --transport http forms https://app.formsdot.com/mcp
```

### Cursor

Add this to `mcp.json` (Cursor Settings → MCP):

```json
{
  "mcpServers": {
    "forms": {
      "url": "https://app.formsdot.com/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "forms": {
      "type": "http",
      "url": "https://app.formsdot.com/mcp"
    }
  }
}
```

### ChatGPT

forms. is also available as an app in ChatGPT. In a client that accepts a custom MCP URL, use `https://app.formsdot.com/mcp` with no authentication.

### Quick test

```bash
curl -s https://app.formsdot.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## License

The MIT License in this repository covers only the files here (this README, `server.json`, and the license text). The forms. hosted service, its PDFs and its skill content are proprietary. See [formsdot.com](https://formsdot.com) for product terms.

## Support

- Product and help: [https://formsdot.com](https://formsdot.com) · help@formsdot.com
- Official MCP Registry: search for `io.github.benjammartin/forms` at [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io)
