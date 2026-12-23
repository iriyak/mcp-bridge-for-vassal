> Markdown version of https://iriyak.github.io/mcp-bridge-for-vassal/faq.html . The {#id} after a heading gives that section's URL: https://iriyak.github.io/mcp-bridge-for-vassal/faq.html?lang=en#id
> Japanese: https://iriyak.github.io/mcp-bridge-for-vassal/faq.ja.md

[← Guide page](https://iriyak.github.io/mcp-bridge-for-vassal/index.md)

# FAQ

MCP Bridge for VASSAL (unofficial, beta).

## Setup {#setup}

### What do I need? {#need}

Windows x64, VASSAL 3.8.x and a game module, and Claude Desktop (to install the `.mcpb` extension) or Claude Code (command-line tool). The AI service is separate, with its own account and terms. Tool results and CLI output are in Japanese for now. See the [guide page](https://iriyak.github.io/mcp-bridge-for-vassal/index.md) and `INSTALL.en.md`.

### How do I connect Claude to VASSAL? {#connect-claude}

Follow one of these three routes in the install guide ([INSTALL.en.md](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/INSTALL.en.md)):

1. The Claude Desktop chat, through the MCP server (stdio, the `.mcpb` extension).
2. A coding agent on another PC, through the MCP server over Streamable HTTP.
3. Claude Code on the same PC, through the command-line tool.

For every route, first put the plugin (`.vmdx`) into VASSAL's plugins folder, then follow that route's steps and import the skills. A short version is on the [guide page](https://iriyak.github.io/mcp-bridge-for-vassal/index.md).

### How do I connect Codex to VASSAL? {#connect-codex}

I have not tested it with Codex. Any app that can start a local MCP server (stdio) or call a Streamable HTTP MCP server with a bearer token can in principle use it: register the `vassal-mcp-server` executable by hand (route 1 above, done manually), or use the HTTP entry (route 2). An app that can run commands on the same PC can also use the command-line tool (route 3). The exact settings differ by app, so see that app's MCP documentation. The skills in the package have only been tested with Claude, and I do not know whether other apps can use them; the command-line tool's own `help` lists its commands.

### How do I connect Cursor to VASSAL? {#connect-cursor}

Same as Codex: I have not tested it with Cursor. See "How do I connect Codex to VASSAL?" above.

### How do I connect VS Code to VASSAL? {#connect-vscode}

Same as Codex: I have not tested it with VS Code. See "How do I connect Codex to VASSAL?" above.

### Which AI apps work with MCP Bridge for VASSAL? {#ai-apps}

Tested: Claude Desktop (MCP over stdio) and Claude Code (the command-line tool). Not tested: every other app. Anything that speaks MCP (stdio or Streamable HTTP), or can run a command-line tool on the same PC, may work, but I make no promise.

### Can I connect multiple AI apps to VASSAL at once? {#multiple-ai-apps}

For looking, yes. For moving things, please take turns.

Multiple apps can ask VASSAL what is on the board at the same time. I have tried this with two at once, not with three or more: the MCP server and the command-line tool together, and the Claude Desktop chat and the Claude Code tab together. Both worked.

Changing the game is different. I have not built a safeguard yet for multiple apps changing the game at the very same moment. If two of them ask to move or change the same piece at nearly the same time, I cannot promise which request wins, or that the result is what either of you meant. So let one app make changes at a time, and use the others only to look. The journal records what was done, if you need to find out afterwards.

### Can I connect multiple VASSAL Players at once? {#multiple-players}

Yes. Each running VASSAL Player opens its own bridge, and the tools and the command-line tool tell them apart by process id (`pid`). If exactly one is running, you do not need to say which. If several are running and no `pid` is given, nothing is executed and the request is refused, with the candidates listed, so it never acts on the wrong game by guessing. I have run War of 1812 and Air Power together, and two War of 1812 sessions, this way.

## About MCP Bridge for VASSAL {#about}

### What can the AI do in VASSAL? {#what-ai-can-do}

Through 24 tools it can list maps, boards, pieces, decks and palettes; take screenshots of a map; read the game journal and history; find places and measure hex distance; move pieces and place pieces from the palette; draw cards from a deck; run a piece's commands; press toolbar buttons; and change Text Labels. It acts like a player inside the running session, and only on what your own player can see. It does not play a side or choose moves on its own: it acts when you ask.

### Which VASSAL versions are supported? {#vassal-versions}

It targets VASSAL 3.8.x. It was tested with 3.8.2 (up to 0.5.0-beta3) and 3.8.4 (0.5.0-beta4, War of 1812 only). Other versions have not been checked. I make no promise about VASSAL 4.

### Does it work on Windows, macOS and Linux? {#operating-systems}

Windows x64 only, for now (tested on Windows 11). No macOS or Linux build is published and none has been tested, but I am considering them.

### Do I need a GPU? {#gpu}

Not for MCP Bridge for VASSAL itself: the plugin, the MCP server and the command-line tool do not use a GPU. VASSAL Player runs as it always does. The AI itself runs on the AI service you connect (here Claude), not on your PC. If you connect an AI app that runs a model on your own machine, that app's own requirements apply.

### Is it a computer opponent? {#computer-opponent}

No. It plays no side and chooses no moves of its own; you stay the player. It is not an emulator and not a replacement for VASSAL: it runs inside the VASSAL Player you already use, with your own modules and saved games.

### Was it written by AI? Can I trust it? {#written-by-ai}

I built it together with Claude: I decided what to build and tested it by hand on real games. I would rather show you what was checked, and what was not (see "What has and has not been checked?"), than ask you to trust it.

### Why is the source not published? {#source-code}

I am still experimenting with the concept, so I have not published it at the moment. I plan to publish it later.

### What does it have to do with VASSAL 4? {#vassal-4}

I make no promise about it. This targets VASSAL 3.8.x only, and is not made or endorsed by the VASSAL project.

### What has and has not been checked? {#checked}

- **Checked on real games:** VASSAL 3.8.2 (up to 0.5.0-beta3) and 3.8.4 (0.5.0-beta4, War of 1812 only), Windows 11, Air Power v1.00 and War of 1812 (v8). Moves, labels, buttons, journal, list completeness and paging. Online play with two players, on Air Power (both the Blue and Red sides) and on War of 1812. Air Power: a label change reached both screens, and a write to a piece restricted to the other side was refused. War of 1812: moves, Undo, dice and drawing from a deck showed up on the other player's screen as expected. Several VASSAL Players at once (War of 1812 with Air Power, and two War of 1812 sessions), selected by pid. The MCP server and the command-line tool at the same time, and the Claude Desktop chat and the Claude Code tab at the same time.
- **Checked by reading the source:** No network calls other than the local listener and local connections. Not checked by monitoring traffic.
- **Not checked:** macOS. Loading a saved game and then paging lists. Heavy load. Other VASSAL versions. Three or more AI apps at once. Multiple apps changing the same piece at the same moment (there is no safeguard for that yet). Third-party code inside the executables. A client that speaks the newest MCP revision (2026-07-28) was only exercised with hand-made requests.

### Can I turn it off temporarily? {#turn-off}

Yes. In Claude Desktop, switch off MCP Bridge for VASSAL in the extension's settings (the on/off toggle); switch it on again when you want it back. For the command-line tool or an MCP server you registered by hand with Claude Code, remove the registration (or simply do not run the command). While it is off, nothing connects to VASSAL. The bridge inside VASSAL Player keeps listening on your own computer, but only a program that has its token can talk to it. To take it out completely, remove `vassal-mcp-bridge.vmdx` from VASSAL's plugins folder and restart VASSAL Player. If you never install it, VASSAL stays exactly as it is.

## Safety {#safety}

### Does it see my opponent's hidden pieces or cards? {#hidden-pieces}

By design, no. It follows VASSAL Player's own rules for what is hidden from your player, the same rules that decide what your screen shows, so it sees only what you can see. Pieces hidden from your player are reported as hidden and are not operated on. Deck contents are not listed, only the number of cards. In my online tests, a write to a piece restricted to the other side was refused, and a drawn card appeared face down with its name absent from the chat. If a module hides something by means other than VASSAL's own, the bridge cannot know that. I have checked this only with Air Power and War of 1812.

### Does the journal record my opponent's hidden information? Could someone read it that way? {#journal-hidden-info}

No. Before anything is written to the journal file, whatever would reveal what a piece hidden from your player is (its kind and state) is removed and replaced with a placeholder. If the bridge cannot tell whether something is visible to you, it leaves it out. Because it is never written to the file, it cannot be read back through the tools, the command-line tool, or by opening the file yourself.

What stays in the journal is what you could also see on your own screen: that a piece moved from one place to another, that a piece was removed, and chat messages. Players' IP addresses are masked too. A piece you hid yourself is visible to you, so it is kept.

### Can my opponent tell when Claude moved a piece? {#opponent-can-tell}

No. Moves go through the same VASSAL code as a mouse click, so in an online game the other player sees them like any other move; they cannot tell them from yours. If you use it in a game against someone, I suggest telling them.

### Does it change my module or saved games? {#module-and-saves}

By design, no. It acts inside the running session, like a player.

### Where does my game data go? {#game-data}

What the assistant reads (piece lists, screenshots, the game log) goes to the AI service you connected, here Claude, only when you ask something that needs it. It is handled under that service's terms, as if you had pasted it into a chat. The bridge itself does not upload anything. Local files: screenshots it took and a journal of game events, kept in VASSAL's settings folder on your computer.

### Is there outbound traffic? {#outbound-traffic}

No. The only data that leaves your computer is what the AI app you use (Claude Desktop or Claude Code) sends to the AI service, as described in "Where does my game data go?". The plugin, the MCP server and the command-line tool make no other outbound connections: they talk only to each other, on your own computer (`127.0.0.1`). The optional HTTP entry does not connect out either; it only listens, and only if you turn it on.

This is by design. I have not monitored network traffic to prove it, and because the source is not published yet, you cannot check it yourself for now; once it is published, anyone can. VASSAL itself has its own network use (online play, update checks), which is unrelated to this project.

### The executables are unsigned. Is that safe? {#unsigned}

I cannot prove it for you. Verify the SHA-256 against `SHA256SUMS` on the [release page](https://github.com/iriyak/mcp-bridge-for-vassal/releases). On 2026-12-21 both executables were uploaded to VirusTotal; in each case 1 of 67 engines flagged the file (a generic heuristic name) and 66 reported nothing. That is not proof either way, so read the reports yourself. The source is not published at the moment (see "Why is the source not published?").

### Is the HTTP entry safe? {#http-entry}

It is off by default. When on, it is plain HTTP with a bearer token: anyone who has the token can move pieces. Use it on a trusted LAN only.

Questions not answered here: please open an [Issue](https://github.com/iriyak/mcp-bridge-for-vassal/issues). Repository: [iriyak/mcp-bridge-for-vassal](https://github.com/iriyak/mcp-bridge-for-vassal).
