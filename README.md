# MCP Bridge for VASSAL (beta)

An **unofficial** companion for VASSAL players: ask Claude about your board and let it make the moves for you. Connect your own VASSAL to Claude and start talking.
It is a bridge that lets Claude (and other MCP clients) look at and operate a running
[VASSAL](https://vassalengine.org/) game: list maps and pieces, take screenshots, read the game journal,
move pieces, press toolbar buttons and change Text Labels.

Built together with Claude: I decided what to build and tested it by hand on real games. The sections below say what was checked and what was not.

> Beta. Windows x64 only for now. Not affiliated with, made by, or endorsed by the VASSAL project.
> Game modules belong to their publishers.

- **Guide page:** https://iriyak.github.io/mcp-bridge-for-vassal/
- **FAQ (safety, data, network traffic, what was tested):** https://iriyak.github.io/mcp-bridge-for-vassal/faq.html
- **Download:** [release page](https://github.com/iriyak/mcp-bridge-for-vassal/releases)
  (check the SHA-256 in `SHA256SUMS`)
- **Feedback / bugs:** [Issues](https://github.com/iriyak/mcp-bridge-for-vassal/issues)

## What it is not

- Not a computer opponent: it plays no side and chooses no moves of its own.
- Not an emulator or a replacement for VASSAL: it runs inside the VASSAL Player you already use.
- It does not see your opponent's hidden pieces or cards.
- By design it does not edit your module files or saved games.

## What is in the download

| Part | What it is |
|---|---|
| `plugin/vassal-mcp-bridge.vmdx` | VASSAL extension (Java). Listens on 127.0.0.1 inside VASSAL Player, token-protected. |
| `*.mcpb` | Claude Desktop extension: the MCP server (24 tools). |
| `bin/vassal-mcp-cli.exe` | The same operations from a terminal (for Claude Code or by hand). |
| `skills/*.zip` | Two Claude skills: how to use the tools, and notes on specific game modules. |
| `INSTALL.md` | Step-by-step install guide in Japanese, also in this repository: [`INSTALL.md`](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/INSTALL.md). The English guide is [`INSTALL.en.md`](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/INSTALL.en.md); the zip contains both. |

## Status and limits (honest list)

- Tested with VASSAL 3.8.2 (up to 0.5.0-beta3) and 3.8.4 (0.5.0-beta4, War of 1812 only) on Windows 11, with the Air Power v1.00 and War of 1812 modules.
  Online play with two players was checked with both: Air Power (Blue and Red sides) and War of 1812.
- Tool results and the CLI output are in Japanese for now. Tool descriptions and the settings labels of the Claude Desktop extension are in English. The zip contains both `INSTALL.md` (Japanese) and `INSTALL.en.md` (English).
- The executables are not code-signed. Windows SmartScreen may warn you.
- The optional HTTP entry (for using it from another PC on your LAN) is plain HTTP with a bearer token.
  Use it on a trusted LAN only.
- No macOS build is published yet.
- Your opponent cannot tell a move made through the bridge from your own move. If you use it in a game against someone, I suggest telling them.
- What the assistant reads (piece lists, screenshots, the game log) goes to the AI service you connected, here Claude. The bridge itself listens only on 127.0.0.1.
- The source code is not published at the moment, because I am still experimenting with the concept. I plan to publish it later. This repository holds the downloads, the install guides and the issue tracker.

## License

MIT, see `LICENSE`. Third-party components: see `THIRD-PARTY-NOTICES.md`.
