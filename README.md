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
| `hc_end` | End an ephemeral session (refuses other terminals) |

## Setup

Requirements: Node.js 18 or newer, and herdr-core's `hc` on PATH (or set `HC_BIN` to its full path).

```json
{ "mcpServers": { "herdr": { "command": "node", "args": ["/path/to/herdr-mcp/server.mjs"] } } }
```

Set `HC_MCP_READONLY=1` in the server's environment to hide the last six tools, the ones that type, start or end anything.

## Ephemeral sessions

`hc_run` with `ephemeral: true` starts a session meant to end when its job is done: a helper, a check, a one-off agent, on this machine or another one (`on`). herdr-core has no such notion, so it is an ordinary terminal with the label `ephemeral=1`, started with `--rm` (hc removes it once it exits). [hc-tui](https://github.com/BTL00/hc-tui) shows these sessions under their machine, in no tab, and tidies away a tab still holding one after it ended. `hc_end` stops and removes an ephemeral session without asking, and refuses any other terminal; `hc_list` with `ephemeral: true` lists only them.

Safety: this server can start programs and type into terminals on your machine, so only connect clients you trust.

## License

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Not affiliated with the herdr project.
