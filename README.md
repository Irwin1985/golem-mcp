# Golem

Golem is an MCP server that lets Claude see and operate a remote Windows machine: run PowerShell, read and write files, take screenshots and manage services.

[Español](README.es.md) · [Deutsch](README.de.md)

It is made for people who support or maintain Windows applications on machines that belong to someone else, with that person's permission. The usual routine is that the customer sends an AnyDesk ID and you do the work by hand. With Golem the customer starts a small agent and sends you one line, and Claude works on that machine with its own tools while every call is written to a log.

## How it works

Golem has two parts.

| Part | Where it runs | What it is |
|---|---|---|
| The agent, `golem.exe` | On the machine you want to work on | A single file that is copied and run. Nothing is installed. It is free |
| The client, `golem-client.exe` | On your machine, next to Claude | A local MCP server over stdio. The tools that act need a license |

1. Install the client. The installer registers the `golem` MCP server in Claude Desktop, Claude Code, Cursor, Codex and OpenCode, and leaves whatever you already had registered alone.
2. On the other machine, someone starts the agent with a double-click. It prints a `golem_connect` line and copies it to the clipboard.
3. Paste that line into the chat. Claude connects and gets the tools of that machine.

The token in that line changes on every run, and the agent shuts itself down after 30 minutes without requests.

## What Claude can do on the remote machine

| Group | Tools |
|---|---|
| Look | `host_info`, `file_info`, `read_file`, `tail`, `list_processes`, `list_monitors`, `screenshot`, `list_com` |
| Act | `run_powershell`, `write_file`, `service`, `start_process`, `kill_process`, `register_dll`, `snapshot`, `reattach_console` |
| Long jobs | `wait`, `jobs`, `kill_job` |
| Desktop windows | `ui_windows`, `ui_controls`, `ui_screenshot`, `ui_set_text`, `ui_click`, `ui_keys`, `ui_focus`, `ui_wait` |
| Connection and files, in the client | `golem_connect`, `golem_disconnect`, `golem_status`, `golem_tools`, `golem_call`, `golem_push`, `golem_pull` |

The agent also publishes two kinds of tools that are yours:

- Every `.ps1` file you leave in `scripts\`, next to the agent, becomes a tool.
- The MCP servers that already live on the remote machine. Declare them in `golem.mcp.json` and the agent starts them and passes their tools through under a prefix.

A call never blocks for long. Past 45 seconds it comes back as "pending" and is resumed with a second call, because an MCP client that gives up on a call restarts the server and every connection is lost.

## Install

| Piece | For whom | Where |
|---|---|---|
| Client | You, on the machine with Claude | [Installation](https://irwinrodriguez.dev/en/docs/golem/installation/) |
| Server kit | A technician or an administrator, on a server or a PC | [Server kit](https://irwinrodriguez.dev/en/docs/golem/server-kit/) |
| Golem Assist | The person asking for help: one window and a twelve-digit number | [Golem Assist](https://irwinrodriguez.dev/en/assist/) |

All the downloads are on the [product page](https://irwinrodriguez.dev/en/products/golem/), signed, with their SHA-256. The [quickstart](https://irwinrodriguez.dev/en/docs/golem/quickstart/) goes from nothing to the first connection.

The installer writes the MCP entry for you. If you prefer to do it by hand, this is the block. The installer also leaves it in `mcp-golem.json`, in the folder where it installs.

```json
{
  "mcpServers": {
    "golem": {
      "command": "C:\\Users\\<you>\\AppData\\Local\\Golem\\golem-client.exe",
      "args": ["proxy"]
    }
  }
}
```

## Evaluation and license

Golem has no trial period. Without a license the client starts in evaluation mode, with the tools that look and one connection at a time, and it asks for no sign-up. The tools that act answer that a license is needed and do nothing.

A license is a one-time payment for the seat of the technician who connects. The agent carries no license: copy it to as many machines as you need. Prices are on the [pricing page](https://irwinrodriguez.dev/en/pricing/) and the details in [Licensing](https://irwinrodriguez.dev/en/docs/golem/licensing/).

## What protects the remote machine

- The token is new on every run and is never read from a file. An old line is worth nothing.
- The connection goes over TLS with a certificate made for that run, and the line carries its fingerprint so the client can pin it. A machine behind a router can use a Cloudflare tunnel.
- The agent is no service and does not start with Windows. It shuts down when it is no longer used.
- `--read-only` starts an agent that only looks.
- `golem-audit.log` gets one line per call and per file moved, without tokens.

Golem is for machines you are allowed to work on. Its [specific terms](https://irwinrodriguez.dev/en/golem-terms/) cover consent, prohibited uses and data.

## Servers with nobody in front of them

The Guardian comes with the Golem Company license. It is a Windows service on the server that listens to nothing from outside while nobody needs it. When a technician with a valid credential knocks, it opens an ordinary Golem session for that technician alone and closes it afterwards. See [Guardian](https://irwinrodriguez.dev/en/docs/golem/guardian/).

## Requirements

Windows on both machines. The client works with Claude Desktop, Claude Code, Cursor, Codex and OpenCode.

## Documentation

The [documentation](https://irwinrodriguez.dev/en/docs/golem/) is on the website, in English, Spanish and German.

## About this repository

This repository holds the public description of Golem. The source code is not published. For questions and bug reports, open an issue here or write to soporte@irwinrodriguez.dev.

Golem is made by Irwin Rodríguez, [irwinrodriguez.dev](https://irwinrodriguez.dev/en/).
