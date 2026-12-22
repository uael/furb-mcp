# furb-mcp

The servers of the [Model Context Protocol](https://modelcontextprotocol.io) for
[furb](https://github.com/uael/furb). It connects a chain to each server and gives the model its tools as typed
functions of Python.

furb carries this kit, so you install nothing to use it. A chain loads it when its work needs it, with
`await skill("mcp")`. To load it in each life, give it in `.furb/config.json` of your project:

```json
{ "skills": { "mcp": true } }
```

## Name your servers

Put them in `.mcp.json` of your project, in the form that Claude Code reads. `mcp.json` in the config folder of furb
holds the servers of all your projects.

```json
{
  "mcpServers": {
    "files": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/your/files"] },
    "notion": { "type": "http", "url": "https://mcp.notion.com/mcp" }
  }
}
```

A server of `.mcp.json` runs only after you approve it, with `await mcp_control("approve", "files")`. A server that
asks for a login gets it with `await mcp_control("login", "notion")`, which opens your browser.

## Use them

- The model reads one line for each server, with its state and its tools.
- `mcp_use("files")` makes a class of the tools of a server. Then
  `await files.read_text_file("/path/to/your/files/a.md")` calls one. A server with few tools has
  its class from the start.
- `mcp_tools(server)` and `mcp_tool(server, name)` tell what each tool takes.
- `mcp_read(server, uri)` reads a resource, and `mcp_prompt(server, name, arguments)` expands a prompt.
- `mcp_control(action, server)` reconnects, enables, disables, approves, logs in or logs out.

[`mcp.pyi`](mcp.pyi) is the contract: it says what each function does.

## What leaves your machine

A call sends its arguments to the server that it names. A server that has a command runs on your machine with your
rights. The kit asks for no approval of a call: `"deny": ["write_file"]` in the entry of a server hides a tool from the
model. The token of a login stays in the Keychain on macOS, and elsewhere in a file that only you can read. To use the
file on macOS too, give `{ "mcp": { "tokens": "file" } }` in `config.json` of the config folder of furb.

## The parts

- `mcp.py` is the word that each chain runs. It makes the acts that the process answers.
- `world/process.py` is that process, on the official SDK. [uv](https://docs.astral.sh/uv/) starts it at the first act
  and installs what its header names. It stands in a folder of its own because Python would otherwise import `mcp.py` in
  place of the SDK, whose package is `mcp` too.

## Run another version

Clone this repository, change it, and give its folder in `.furb/config.json` of your project. It then plays in place of
the one that furb carries:

```json
{ "skills": { "mcp": "path/to/furb-mcp" } }
```

## Test a change

The suite runs in a clone of furb, on the engine and the helpers of furb. Commit your change, then run these commands
in the clone of furb:

```sh
rm -r .agents/skills/mcp && mkdir .agents/skills/mcp
git -C path/to/furb-mcp archive HEAD | tar -x -C .agents/skills/mcp
cargo xtask test python -- .agents/skills/mcp --no-cov
```

Each sentence of `mcp.pyi` has one test in `test/`, whose docstring is that sentence. `test/outside/` holds the tests of
the process, against servers on your machine. The workflow of this
repository runs both on the commit of furb that `FURB` names there.

## Give a change to furb

furb carries a copy of this repository at one commit. After a change lands here, name its commit in
[`.agents/skills/pins.toml`](https://github.com/uael/furb/blob/main/.agents/skills/pins.toml) of furb, and run
`cargo xtask pins --fetch` there.

## License

[AGPL-3.0-only](LICENSE), as furb.
