# Pagetag MCP server

[![mcptry](https://mcptry.com/badge/ai.pagetag/qr)](https://mcptry.com/servers/ai.pagetag/qr)

Ask your AI assistant for a QR code and get a file you can print. One address, no key, no sign-up:

```
https://mcp.pagetag.ai/mcp
```

Made by [Pagetag](https://pagetag.ai): QR codes and NFC tags that open a page you can edit after printing, such as pet tags, rental guides and tap-to-share cards. This server only makes static codes.

## Add it

Claude Code:

```bash
claude mcp add --transport http pagetag https://mcp.pagetag.ai/mcp
```

Cursor and other apps that keep MCP servers in a JSON file:

```json
{
  "mcpServers": {
    "pagetag": { "url": "https://mcp.pagetag.ai/mcp" }
  }
}
```

In an app with a settings screen, look for “Add custom connector” or “Add MCP server” and paste the address.

## Tools

| Tool | What you get |
| --- | --- |
| `create_qr_code` | A QR code as SVG or PNG, from a link, any text, or a ready-made type: Wi‑Fi login, contact card, Venmo, Cash App, PayPal, Google review link, WhatsApp, calendar event and more. It also says how small the code can be printed. |
| `list_qr_types` | The ready-made types and the fields each one takes. |
| `check_qr_print_size` | Whether a code will scan at the width you plan to print it and the distance people stand at, and the smallest width that works. |

All three only read: nothing is created on a server and nothing is stored.

## Things to ask

- Make a Wi‑Fi QR code for the network “Harbor Guest”, password latte2026, and save it as an SVG.
- I’m printing this link on a 1 inch sticker. Will it scan?
- Make a Venmo QR code for @ana-bakes for my market booth sign.
- How wide does this code need to be on a poster people read from 10 feet away?

## Good to know

- **Static codes.** The content is inside the code, so a printed code can’t be changed later. For a code that opens a page you can edit after printing (pet tag, rental guide, payment page), use the [Pagetag editor](https://pagetag.ai).
- **Limit.** 60 tool calls a minute per IP address.
- **Safety.** A link to a known phishing site gets no code.
- **Privacy.** The server draws the code and sends it back. It keeps no copy of what is in the code. See the [privacy policy](https://pagetag.ai/privacy).
- **Protocol.** Streamable HTTP, one JSON answer per POST, no session. Answers MCP 2026-07-28 requests and the `initialize` handshake of earlier versions.

## Problems and questions

Something not working, or a question about the server? [Open an issue](https://github.com/yize8/pagetag-mcp/issues) or email [hello@pagetag.ai](mailto:hello@pagetag.ai). Tell us which app you use and what you asked for.

Docs: <https://pagetag.ai/mcp> · Without MCP, the same codes come from one URL: <https://pagetag.ai/qr-api>

Name in the MCP Registry: `ai.pagetag/qr`
