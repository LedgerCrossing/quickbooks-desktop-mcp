# LedgerCrossing — MCP server and HTTP API for QuickBooks Desktop

<!-- mcp-name: com.ledgercrossing/quickbooks-desktop -->

LedgerCrossing gives QuickBooks Desktop (Pro, Premier, Enterprise) an HTTP/qbXML API and an MCP
server that your apps and AI agents can reach from anywhere: the internet through
[LedgerCrossing Remote](https://ledgercrossing.com/remote), your office network, or the same machine.

Claude, ChatGPT, Gemini, Grok Build (formerly Cursor), VS Code and any other MCP client get seven tools covering all 240 qbXML
operations, with lookups and changes in separate tools. Your own code gets `POST /api/v1/qbxml`: send qbXML, get qbXML back. No SOAP service
to host, and no Web Connector polling.

**This repository holds documentation, examples, the MCP Registry entry (`server.json`) and, in its
releases, the Claude Desktop extension bundle (`.mcpb`).** The LedgerCrossing app itself is a commercial Windows
app: a one-time purchase, licensed per machine, with unlimited company files. See
[ledgercrossing.com](https://ledgercrossing.com) for pricing. Its source is not in this repository, and
nothing here works without the app installed on the QuickBooks machine.

> **Compatibility:** LedgerCrossing works with anything that can make a web request. Off-the-shelf
> apps that sync through the Web Connector today are controlled by their vendors, and LedgerCrossing
> is not a replacement underneath them. If you (or your developer) control the integration,
> switching is straightforward: send the same qbXML you send today as an HTTP POST.

## Why QuickBooks Desktop needs this

QuickBooks Desktop has no cloud API. It accepts qbXML only through a COM interface on the machine
where it runs. Intuit's official AI connectors cover QuickBooks Online, not Desktop. LedgerCrossing
runs beside QuickBooks on that machine and turns it into an endpoint your tools can call.

## Connect an AI client

Pick the path by where the AI runs relative to the QuickBooks computer.

| Client | From | How | Needs |
|---|---|---|---|
| claude.ai, ChatGPT, Gemini, Grok, Grok Bot, Meta Muse, Gemini CLI | anywhere | [LedgerCrossing Remote](https://ledgercrossing.com/docs/connect) ($39/mo) | sign in with an AI login you create in LedgerCrossing (OAuth); the Gemini app needs LedgerCrossing 1.18.3 or later, Grok Bot 1.15.2 or later, Meta Muse 1.15.1 or later |
| Claude Desktop | the QuickBooks computer | [`.mcpb` bundle](#claude-desktop) | nothing to copy |
| Claude Desktop | another computer in the office | `.mcpb` bundle + address and API key | **Settings > Allowed Connections > Local network** turned on |
| Claude Code, Grok Build (formerly Cursor), VS Code | any of the above | [HTTP config](#claude-code-grok-build-formerly-cursor-vs-code) | MCP URL + API key (same machine or office); sign-in over Remote |
| Codex, Gemini CLI | the QuickBooks computer or the office | [quickstart](https://ledgercrossing.com/docs/mcp#codex-and-gemini-cli) | nothing on the QuickBooks computer (stdio); MCP URL + API key from another computer |

The MCP endpoint is `http://<machine>:8284/mcp` (streamable HTTP). **Settings > Allowed
Connections** in the app shows the exact address and the API key.

### Claude Desktop

1. Download `ledgercrossing.mcpb` from this repository's
   [latest release](../../releases/latest).
2. In Claude Desktop open **Settings > Extensions > Advanced settings > Extension Developer >
   Install Extension…** and pick the file. (Windows has no file association for `.mcpb`, so
   double-clicking it won't work.)
3. On the QuickBooks computer, leave the extension's three settings blank and enable it. On another
   office computer, copy the **MCP Server** address and **API key** from LedgerCrossing's
   **Settings > Allowed Connections > Local network** into **LedgerCrossing address (optional)** and
   **API key (optional)**. If HTTPS is on, also paste the fingerprint from **Settings > Advanced**
   into **TLS fingerprint (optional)**.

If LedgerCrossing.exe is set to **Run this program as an administrator**, extensions older than
1.15.4 can't connect and Claude shows only "Server disconnected". Install the 1.15.4 or later bundle
from the latest release.

Prefer a config file? See [`examples/mcp-configs/claude_desktop_config.json`](examples/mcp-configs/claude_desktop_config.json)
(stdio mode, same machine only).

### Claude Code, Grok Build (formerly Cursor), VS Code

```
claude mcp add --transport http quickbooks http://localhost:8284/mcp --header "X-Api-Key: YOUR_KEY"
```

Grok Build (formerly Cursor) and VS Code configs are in [`examples/mcp-configs/`](examples/mcp-configs/). From another
office computer, replace `localhost` with the machine's name. From anywhere, connect over
LedgerCrossing Remote, signing in with an AI login, the same way as claude.ai (see
[/docs/connect](https://ledgercrossing.com/docs/connect)).

Then ask: *"Which customers are 60+ days overdue?"*

### Gemini CLI

On the QuickBooks computer, install the extension:

```
gemini extensions install https://github.com/LedgerCrossing/quickbooks-desktop-mcp
```

The extension starts LedgerCrossing in MCP mode (stdio), so there's no key to copy. Run Gemini CLI as
the same Windows user that runs LedgerCrossing, and trust the folder when Gemini asks: in an
untrusted folder Gemini CLI turns off every MCP server. Gemini asks before each tool call, so expect to
approve each call. From another computer in the office, use the HTTP config in the
[quickstart](https://ledgercrossing.com/docs/mcp#codex-and-gemini-cli) instead. A `ledgercrossing` entry in your Gemini
`settings.json` takes precedence over the extension's.

## The seven tools

| Tool | What it does |
|---|---|
| `list_operations` | Lists or searches the 240 qbXML operations, with category and minimum QuickBooks version |
| `get_operation` | Full field reference for one operation (element order, required fields, max lengths, enums), plus a minimal example request |
| `validate_qbxml` | Checks a request against the catalog without touching QuickBooks |
| `read_quickbooks` | Runs a query or report in QuickBooks Desktop and returns the response. Refuses any request that would change data |
| `write_quickbooks` | Adds, modifies, deletes or voids records in QuickBooks Desktop. Refuses requests that change nothing |
| `explain_error` | Turns a QuickBooks status code into what went wrong and what to change |
| `get_status` | Is QuickBooks up, which company file is open, is the bridge connected |

The agent discovers what it needs on demand (`list_operations` → `get_operation` →
`validate_qbxml` → `read_quickbooks` or `write_quickbooks`), so the catalog never floods its context.
Every tool carries a title and MCP annotations: `write_quickbooks` is the only one marked
destructive, and the other six are marked read-only. In LedgerCrossing 1.16.0, `read_quickbooks`
and `write_quickbooks` replaced `run_qbxml`; prompts and agent setups that name `run_qbxml` need the
new names.

**Before you connect an agent:** it can write. On the QuickBooks computer and the office network,
`write_quickbooks` can add, change, delete and void records, with the same power as the HTTP API. Over
LedgerCrossing Remote, every AI login starts read-only until the owner allows changes. Open-ended
list and transaction queries are refused by default,
and QuickBooks' Audit Trail records every posted transaction. Connect agents you trust, to company
files you mean them to touch.

## Call it from your own code

```bash
curl -s http://localhost:8284/api/v1/qbxml \
  -H "X-Api-Key: YOUR_KEY" -H "Content-Type: application/json" \
  -d '{"qbxml": "<?xml version=\"1.0\"?><?qbxml version=\"13.0\"?><QBXML><QBXMLMsgsRq onError=\"stopOnError\"><CustomerQueryRq><MaxReturned>10</MaxReturned></CustomerQueryRq></QBXMLMsgsRq></QBXML>"}'
```

More in [`examples/`](examples/): Python, Node.js and PowerShell, plus validating a request
before sending it.

| Endpoint | Purpose |
|---|---|
| `POST /api/v1/qbxml` | Run a qbXML request |
| `POST /api/v1/validate` | Validate qbXML against the catalog, no QuickBooks round-trip |
| `GET /api/v1/docs?search=` | Search the operation catalog |
| `GET /api/v1/docs/{operation}` | Field reference for one operation, e.g. `CustomerQuery` |
| `GET /api/v1/errors/{code}` | Explain a QuickBooks status code |
| `GET /api/v1/health` | Liveness check |
| `POST /mcp` | MCP endpoint (streamable HTTP) |

## Reach it from anywhere

- **Internet:** [LedgerCrossing Remote](https://ledgercrossing.com/remote) ($39/mo), a managed
  HTTPS relay with AI logins you create in LedgerCrossing, which claude.ai, ChatGPT, Gemini, Grok,
  Grok Bot and Meta Muse require; Gemini CLI can use it too. Clients that can send an API key header can also use your own tunnel
  ([guide](https://ledgercrossing.com/docs/quickbooks-remote-access-cloudflare-tunnel)).
- **Office network:** turn on **Settings > Allowed Connections > Local network**; the app requires
  an API key first and manages its own firewall rule.
- **Same machine:** `http://localhost:8284`.

## Requirements

- Windows 10 or 11, or Windows Server 2016–2025, with QuickBooks Desktop Pro, Premier or Enterprise,
  2019 and later. Older versions back to 2014 use the same Intuit connection and should work, though
  we haven't tested them; the 30-day guarantee covers you.
- QuickBooks doesn't need to be open: LedgerCrossing starts it and opens the company file when your
  assistant asks.
- By default each request names its company file (QuickBooks File page: The caller names the file in
  each request). Ask your agent to use a file by name, or choose Always use this company file on the same page.
- LedgerCrossing installed and activated on that machine (1.18.3 or later for the Gemini app, 1.15.2 or
  later for Grok Bot, 1.15.1 or later for Meta Muse).

## Links

- Product and pricing: https://ledgercrossing.com
- MCP quickstart: https://ledgercrossing.com/docs/mcp
- Connect Claude to QuickBooks Desktop, every option compared: https://ledgercrossing.com/connect-claude-to-quickbooks-desktop
- claude.ai and ChatGPT setup: https://ledgercrossing.com/docs/connect
- Support: support@ledgercrossing.com

## License

The documentation, examples and `server.json` in this repository are MIT licensed (see
[LICENSE](LICENSE)). The LedgerCrossing app and the `.mcpb` bundle are commercial software,
licensed per machine under the terms at [ledgercrossing.com](https://ledgercrossing.com). The MIT
license does not cover them.

---

QuickBooks is a registered trademark of Intuit Inc. LedgerCrossing is an independent product for
QuickBooks Desktop and is not affiliated with or endorsed by Intuit. Client names belong to their
respective owners.
