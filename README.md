# herdr-mcp

Unofficial MCP server that wraps the [herdr-core](https://github.com/herdrdev/herdr-core) `hc` CLI.

I wanted to keep using the Claude interface (desktop, and through it the phone app) to see and steer my Herdr terminals, without adding much on top. So there is no extra app or UI, only one file with zero dependencies.

## Tools

| Tool | What it does |
|---|---|
| `hc_list` | List terminals and their status |
| `hc_get` | Show one terminal's record |
| `hc_read` | Read a terminal's screen, with optional scrollback |
| `hc_wait` | Wait until a terminal stops working or prints a given text |
| `hc_templates` | List the templates `hc_run` can start |
| `hc_send` | Paste text into a terminal and press Enter |
| `hc_keys` | Press named keys, for example to answer a dialog |
| `hc_interrupt` | Stop the current turn without ending the program |
| `hc_run` | Start a new terminal in the background |
| `hc_kill` | End a terminal's program |

## Setup

Requirements: Node.js 18 or newer, and herdr-core's `hc` on PATH (or set `HC_BIN` to its full path).

```json
{ "mcpServers": { "herdr": { "command": "node", "args": ["/path/to/herdr-mcp/server.mjs"] } } }
```

Set `HC_MCP_READONLY=1` in the server's environment to hide the last five tools, the ones that type, start or end anything.

Safety: this server can start programs and type into terminals on your machine, so only connect clients you trust.

## License

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Not affiliated with the herdr project.
