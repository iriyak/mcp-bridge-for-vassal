# MCP Bridge for VASSAL (beta)

An **unofficial** companion for VASSAL players: ask Claude about your board and let it make the moves for you. Connect your own VASSAL to Claude and start talking.
It is a bridge that lets Claude (and other MCP clients) look at and operate a running
[VASSAL](https://vassalengine.org/) game: list maps and pieces, take screenshots, read the game journal,
move pieces, press toolbar buttons and change Text Labels.

> Beta. Windows x64 only for now. Not affiliated with, made by, or endorsed by the VASSAL project.
> Game modules belong to their publishers.

- **Guide page:** https://iriyak.github.io/mcp-bridge-for-vassal/
- **Download:** [release page](https://github.com/iriyak/mcp-bridge-for-vassal/releases)
  (check the SHA-256 in `SHA256SUMS`)
- **Feedback / bugs:** [Issues](https://github.com/iriyak/mcp-bridge-for-vassal/issues)

## What is in the download

| Part | What it is |
|---|---|
| `plugin/vassal-mcp-bridge.vmdx` | VASSAL extension (Java). Listens on 127.0.0.1 inside VASSAL Player, token-protected. |
| `*.mcpb` | Claude Desktop extension: the MCP server (24 tools). |
| `bin/vassal-mcp-cli.exe` | The same operations from a terminal (for Claude Code or by hand). |
| `skills/*.zip` | Two Claude skills: how to use the tools, and notes on specific game modules. |
| `INSTALL.md` | Step-by-step install guide in Japanese, also in this repository: [`INSTALL.md`](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/INSTALL.md). The English guide is [`INSTALL.en.md`](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/INSTALL.en.md); the zip contains both. |

## Status and limits (honest list)

- Tested with VASSAL 3.8.2 on Windows 11, with the Air Power v1.00 and War of 1812 modules.
  Online play with two players was checked with Air Power only.
- Tool results and the CLI output are in Japanese for now. Tool descriptions and the settings labels of the Claude Desktop extension are in English. The zip contains both `INSTALL.md` (Japanese) and `INSTALL.en.md` (English).
- The executables are not code-signed. Windows SmartScreen may warn you.
- The optional HTTP entry (for using it from another PC on your LAN) is plain HTTP with a bearer token.
  Use it on a trusted LAN only.
- No macOS build is published yet.

## License

MIT, see `LICENSE`. Third-party components: see `THIRD-PARTY-NOTICES.md`.
