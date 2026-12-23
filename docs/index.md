> Markdown version of https://iriyak.github.io/mcp-bridge-for-vassal/index.html . The {#id} after a heading gives that section's URL: https://iriyak.github.io/mcp-bridge-for-vassal/index.html?lang=en#id
> Japanese: https://iriyak.github.io/mcp-bridge-for-vassal/index.ja.md

(Windows x64) (Unofficial)

# MCP Bridge for VASSAL (Beta)

Connect Claude to your VASSAL, and it becomes a companion for your games. Ask it about what is on your board, and let it make the moves for you if you like. It is not a computer opponent, an emulator or a replacement for VASSAL.

[Download the release](https://github.com/iriyak/mcp-bridge-for-vassal/releases)

## What it is {#what}

MCP Bridge for VASSAL is an unofficial plugin that lets an AI assistant you choose (Claude) look at your running VASSAL game and, when you ask, do what you could do by hand: list maps and pieces, take screenshots, read the game journal, move pieces, press toolbar buttons and change Text Labels. Think of a well-read helper looking over your shoulder, not the person across the table.

## What it is not {#whatnot}

- Not a computer opponent. It plays no side and chooses no moves of its own; you stay the player.
- Not an emulator, and not a replacement for VASSAL. It runs inside the VASSAL Player you already use, with your own modules and saved games.
- It does not see your opponent's hidden pieces or cards. Pieces hidden from your player are reported as hidden and are not operated on, and deck contents are not listed, only the number of cards.
- By design it does not edit your module files or saved games. It acts inside the running session, like a player. It does keep a few local files of its own in VASSAL's settings folder: screenshots it took, and a journal of game events.

More on safety, data, hidden information, and what was tested and what was not: see the [FAQ](https://iriyak.github.io/mcp-bridge-for-vassal/faq.md).

## Why I made it {#why}

What I wanted is a personal assistant who knows VASSAL well, with Claude in that role (the knowledge comes from the skills in the package). I am not building a computer opponent. I am building an inspector for the live objects inside a running VASSAL, one that can also act, and I gave it two interfaces: MCP tools and a command-line tool. It is like a live inspector you can talk to: through Claude, VASSAL comes to you. Two things set this off: the Apple Knowledge Navigator video, and [Blender MCP](https://github.com/ahujasid/mcp-for-blender). I wanted the same for VASSAL.

I built it together with Claude: I decided what to build and tested it by hand on real games. I would rather show you what was checked, and what was not (see the [FAQ](https://iriyak.github.io/mcp-bridge-for-vassal/faq.md)), than ask you to trust it.

## How it works {#how}

The Bridge, a VASSAL plugin (`.vmdx`), opens a token-protected port on `127.0.0.1` inside VASSAL Player. The MCP server (packaged as a Claude Desktop extension) and the CLI (a command-line tool) talk to it, so Claude can use the game through 24 MCP tools. Actions go through the same code paths a human uses, so in an online game other players see them like any other move: your opponent cannot tell them from your own. If you use it in a game against someone, I suggest telling them.

An AI can easily mistake a cut-off list for the whole list, and then act as if the missing pieces do not exist. To prevent that, every list the bridge returns says whether it is complete, and if it was cut off, how many items there are in total. Claude can then tell "nothing more" from "there is more I have not seen", and ask for the rest.

![Architecture: three ways in — (1) Claude Desktop over MCP stdio, (2) an MCP host on another PC over Streamable HTTP, (3) the command-line tool directly — all reaching the same bridge inside VASSAL Player through a custom JSON-RPC-like protocol over TCP on 127.0.0.1.](https://iriyak.github.io/mcp-bridge-for-vassal/architecture-en.png)

Three ways in: (1) MCP over stdio, (2) MCP over Streamable HTTP from another PC, (3) the command-line tool, which bypasses the MCP server. All end at the same bridge.

## What you need {#need}

- VASSAL 3.8.x (tested with 3.8.2 up to 0.5.0-beta3; 0.5.0-beta4 tested with 3.8.4) and a game module.
- Windows x64 (tested on Windows 11). No macOS build is published yet.
- Claude Desktop, to install the `.mcpb` extension. Claude Code can use the command-line tool instead.

## Install, in short {#install}

1. Download the zip from the [release page](https://github.com/iriyak/mcp-bridge-for-vassal/releases) and check its SHA-256:
   ```
   Get-FileHash .\vassal-mcp-plugin-<version>-win-x64.zip -Algorithm SHA256
   ```
   Compare the result with `SHA256SUMS` on the release page.
2. Unzip it. Copy `plugin/vassal-mcp-bridge.vmdx` into `%APPDATA%\VASSAL\plugins` and restart VASSAL Player.
3. In Claude Desktop, install the `.mcpb` file (Settings, Extensions), or register the server by hand. Restart Claude Desktop completely.
4. Import the two skills in `skills/` into Claude. Do not skip this step: they tell Claude how to use the tools.
5. Open a game in VASSAL Player and ask Claude what is on the map.

The full step-by-step guide is in the zip, in English (`INSTALL.en.md`) and Japanese (`INSTALL.md`). Both are also online: [INSTALL.en.md](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/INSTALL.en.md) (English), [INSTALL.md](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/INSTALL.md) (Japanese).

## Please read before you try it {#read}

- **Beta software.** Some features are not supported yet, and later versions may make breaking changes (tool names, arguments, output formats and settings may change without a compatibility layer).
- **Unsigned executables.** Windows SmartScreen may say "unknown publisher". Verify the SHA-256 and decide for yourself.
- **Antivirus check.** On 2026-12-21 both executables were uploaded to VirusTotal. In each case only 1 of 67 engines flagged the file (Gridinsoft (no cloud), a generic heuristic name, `Trojan.Heur!.02A54023`) and the other 66 reported nothing. That is not proof either way: compare the SHA-256 and read the reports yourself: [server](https://www.virustotal.com/gui/file/fce121699273c74bd360e666d386afd770a3267b79e50fe5df052cddf888029e), [CLI](https://www.virustotal.com/gui/file/48dc0901db1c5472c3e5c282cd1ab47391ccae9306cde37c8ea2ab846c5e8691).
- **Optional HTTP entry** (to use it from another PC on your LAN) is plain HTTP with a bearer token. Anyone who has the token can move pieces. Trusted LAN only; it is off by default.
- **Where your game data goes.** What the assistant reads (piece lists, screenshots, the game log) goes to the AI service you connected, here Claude, under that service's terms, as if you had pasted it into a chat. The bridge itself sends nothing anywhere. Details are in the [FAQ](https://iriyak.github.io/mcp-bridge-for-vassal/faq.md#safety).
- **Output language.** Tool results and CLI output are Japanese for now.

## Feedback {#feedback}

Please open an [Issue](https://github.com/iriyak/mcp-bridge-for-vassal/issues). Useful details: the first lines of `BUILD-INFO.txt`, your Windows build, the output of `vassal-mcp-cli ping` and `vassal-mcp-cli info`, and which way you used it (Claude Desktop, Claude Code, HTTP). Do not paste your HTTP token.

GitHub repository (releases, issues, install guides): [iriyak/mcp-bridge-for-vassal](https://github.com/iriyak/mcp-bridge-for-vassal). It holds no source code: the source is not published at the moment, because I am still experimenting with the concept. I plan to publish it later.

Unofficial. This project is not part of, made by, or endorsed by the VASSAL project; "VASSAL" is the name of that project. Game modules and their artwork belong to their publishers, and none are included. MIT License ([LICENSE](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/LICENSE)); see also the [third-party notices](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/THIRD-PARTY-NOTICES.md).
