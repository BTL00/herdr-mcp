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
| `hc_exec` | Run a single non-interactive command without a terminal (returns stdout/stderr/exit code) |
| `hc_run` | Start a new terminal in the background |
| `hc_kill` | End a terminal's program |
| `hc_end` | End and remove an ephemeral session (refuses other terminals) |

## Setup

Requirements: Node.js 18 or newer, and herdr-core's `hc` on PATH (or set `HC_BIN` to its full path).

```json
{ "mcpServers": { "herdr": { "command": "node", "args": ["/path/to/herdr-mcp/server.mjs"] } } }
```

Set `HC_MCP_READONLY=1` in the server's environment to hide the last seven tools, the ones that type, start or end anything.

## Ephemeral sessions

For quick one-off commands or checks (`hostname`, `git status`, a test run), use `hc_exec` — it runs the command directly (locally or on another machine via `on`) and returns its output without creating a terminal.

For a longer-lived or interactive session meant to end when its job is done (a helper, a watcher, a one-off agent, on this machine or another via `on`), use `hc_run` with `ephemeral: true`. herdr-core has no such notion, so it is an ordinary terminal with the label `ephemeral=1` (started without `--rm`, so even if a command exits quickly its output stays readable via `hc_read`). [hc-tui](https://github.com/BTL00/hc-tui) shows live ephemeral sessions under their machine, in no tab, and tidies away a tab still holding one after it ended. `hc_end` stops (if live) and removes an ephemeral session (`hc kill` + `hc rm`) without asking, and refuses any other terminal; `hc_list` with `ephemeral: true` lists only them.

Safety: this server can start programs and type into terminals on your machine, so only connect clients you trust.

## License

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Not affiliated with the herdr project.
