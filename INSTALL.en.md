# MCP Bridge for VASSAL 0.5.0-beta4 — Windows (x64) beta: installation guide

日本語版: [INSTALL.md](INSTALL.md)

A set of parts that lets Claude look at, and operate, the game you have open in VASSAL Player.
**It is unofficial and third-party. It has no connection with the VASSAL project, and is not endorsed or supported by it.**
This is a beta. The main goal is to find out **whether you can install it and whether it connects**.

This guide is for Windows (x64). Steps that differ between Windows and macOS are marked **[Windows]** or **[macOS]** (this copy contains only the Windows (x64) parts).

Notes on language: the tool results and the CLI output are **in Japanese for now**. The tool descriptions and the settings labels of the Claude Desktop extension are in English. The names of Claude Desktop's own menus are given as in its English interface and may differ slightly between app versions.

## What is in the package

| Where | What |
|---|---|
| `plugin/vassal-mcp-bridge.vmdx` | The VASSAL extension (the bridge). It runs inside VASSAL Player and is the entry point for the Claude side |
| `vassal-mcp-plugin-0.5.0-beta4-win-x64.mcpb` | The Claude Desktop extension that installs the MCP server (the server executable is inside it) |
| `bin/vassal-mcp-cli` | A command-line tool to operate VASSAL. Used for the connection check and from Claude Code |
| `skills/*.zip` | Skills that tell Claude what the tools can and cannot do, what order to check things in, and what to watch for |
| `LICENSE`, `THIRD-PARTY-NOTICES.md` | The license of this software (MIT), and the third-party components it contains or is built against, with their licenses |
| `BUILD-INFO.txt` | Where this build came from (please attach it when you report a problem) |

You do **not** need Node, bun, a JDK or the like. You need only these two:

- VASSAL **3.8.2 or later** (beta4 checked on 3.8.4; checked on 3.8.2 up to beta3)
- Claude Desktop (or Claude Code)

## Which way will you use it?

There are three ways for Claude to reach VASSAL. Pick the steps for the one you want.

![The three ways (①②③) in which Claude reaches the bridge in VASSAL Player](docs/architecture-en.png)

(If the picture does not show in your viewer, the table below has the same information. The numbers ①②③ are the same as on the project page.)

| How you use it | Route | Steps you need |
|---|---|---|
| ① From the Claude Desktop chat | MCP server (stdio) | 1 → 2 → 3 → 4 → 6 |
| ② From a coding agent on another PC | MCP server (Streamable HTTP) | 1 → 3 → 5 → 6 |
| ③ From Claude Code on the same PC (including Desktop's Code tab) | CLI | 1 → 2 (put the CLI on your PATH) → 4 → 6 |

- Step 1 (putting the extension into VASSAL) is needed for every way, and step 6 (check that it works) is the last step of every way.
- The CLI works **only on the PC that runs VASSAL**. From another PC, connect to the MCP server over HTTP (route ②, step 5).

## 1. Put the extension (.vmdx) into VASSAL

Copy `plugin/vassal-mcp-bridge.vmdx` into VASSAL's `plugins` folder. Create the folder if it does not exist.

**[Windows]** The location is `%APPDATA%\VASSAL\plugins`, that is, `C:\Users\<your name>\AppData\Roaming\VASSAL\plugins` (paste it into the Explorer address bar to open it; `AppData` is a hidden folder).

- If an older version (such as `vassal-mcp-bridge-0.x.x.vmdx`) is there, delete it. Otherwise two copies are loaded.
- Do not rename the file (the name is recorded in saved games as the plugin name).

Start VASSAL and **open a game module in the Player** (not the Editor). The extension is loaded automatically.

## 2. Check the connection

Without using Claude, check that VASSAL and the bridge can talk, using the CLI (`vassal-mcp-cli`). With a module open in VASSAL Player, run the following in a terminal.

**[Windows]** Open PowerShell in the folder that contains `bin\vassal-mcp-cli.exe`, then:

```
.\bin\vassal-mcp-cli.exe ping
.\bin\vassal-mcp-cli.exe info
```

If "Windows protected your PC" appears the first time, choose "More info" → "Run anyway" (the executable is not code-signed).

- If `ping` shows the versions of VASSAL and the bridge, the connection works.
- If `info` shows the name of the open module and so on, it is a success.
- If it says the bridge was not found (the message is in Japanese: 「ブリッジが見つかりません」), check that a module is open in VASSAL Player and that the copy destination in step 1 is right.

### Using the CLI from Claude Code (route ③, optional)

To use `vassal-mcp-cli` from Claude Code (including Claude Desktop's Code tab), **put the executable in a fixed place and add that place to your PATH**. Then Claude can simply call `vassal-mcp-cli` without searching for it, and you need not name the extracted folder every time.

**[Windows]** In PowerShell, from the extracted folder (where `bin` is):

```powershell
$dir = "$env:LOCALAPPDATA\Programs\vassal-mcp"
New-Item -ItemType Directory -Force $dir | Out-Null
Copy-Item .\bin\vassal-mcp-cli.exe $dir
$p = [Environment]::GetEnvironmentVariable("Path", "User")
if (($p -split ";") -notcontains $dir) { [Environment]::SetEnvironmentVariable("Path", ($p.TrimEnd(";") + ";" + $dir), "User") }
```

Then quit Claude Desktop completely, including from the icon in the system tray, and start it again (the PATH is read at startup). Ask Claude Code to "run `vassal-mcp-cli ping`".

- If it says the command is not found, tell Claude where it is: "I cannot find `vassal-mcp-cli`. The folder where I extracted `bin` is ●●." The bundled skill says: when the location is unknown, ask instead of searching the whole disk.
- To skip the permission prompt on every run, register `vassal-mcp-cli` in Claude Code's permission rules.
- This way of using it does not need step 3 (registering the MCP server). Do install the skills (step 4).

## 3. Register the MCP server with Claude

What you register here is the **MCP server `mcp-bridge-for-vassal`**. It talks to the bridge inside VASSAL and hands Claude the tools whose names start with `vassal_` (look at maps and pieces, move pieces, press buttons, read the record of operations, and so on). It is needed for route ① (the Claude Desktop chat) and for route ② (HTTP from another PC, step 5). If you use only the CLI, you do not need it.

There are two ways to register it.

- **Claude Desktop**: install the `.mcpb` as an extension (next section).
- **Claude Code (manual)**: when the `.mcpb` cannot be used, or when you want to register it directly with Claude Code (the section after that).

### Claude Desktop (.mcpb)

Open Claude Desktop's Settings → Extensions and drag and drop `vassal-mcp-plugin-0.5.0-beta4-win-x64.mcpb` there. An install dialog appears; check its contents and choose Install.

- A warning appears saying, in effect, that the extension gets access to the data on your computer and that its publisher information has not been verified by Anthropic. This is the normal notice for an extension that is not signed. The extension runs only on your own PC, as the bundled executable (unless you use the HTTP of step 5), and talks to VASSAL over 127.0.0.1.
- The "upload plugin" screen (which accepts only `.zip`, `.plugin`, `.skill` and `.md`) is a different feature. You cannot upload a `.mcpb` there.
- If you cannot find "Extensions", or the file cannot be imported, use "Register it manually" below.

After installing, **quit Claude Desktop completely** and start it again. **[Windows]** Do not only close the window; quit it from the icon in the system tray as well. If Settings → Extensions shows `MCP Bridge for VASSAL` as enabled, the registration worked.

### Register it manually (when the .mcpb cannot be used, and for Claude Code)

A `.mcpb` is a zip. **[Windows]** Change the extension to `.zip` and extract it and you will find the executable (`vassal-mcp-server`) in `server/`. Put it anywhere you like and give its full path. Register it under the name `mcp-bridge-for-vassal` (the same name as the .mcpb).

**[Windows]** For Claude Desktop, add it to `mcpServers` in `%APPDATA%\Claude\claude_desktop_config.json` (that is, `C:\Users\<your name>\AppData\Roaming\Claude\claude_desktop_config.json`). In JSON, write each `\` doubled as `\\`.

```json
{
  "mcpServers": {
    "mcp-bridge-for-vassal": {
      "command": "C:\\Users\\<your name>\\Documents\\vassal-mcp-server.exe"
    }
  }
}
```

For Claude Code:

```
claude mcp add mcp-bridge-for-vassal -- "C:\Users\<your name>\Documents\vassal-mcp-server.exe"
```

## 4. Install the skills

The two zips in `skills/` hold the domain knowledge of this tool: what the tools can and cannot do, in what order to check things, and what to be careful about. We recommend installing them so that Claude uses the tools and the CLI correctly.

- **Claude Desktop (including the Code tab)**: open Plugins, go to adding Skills, then to the upload screen, drop both zips together and upload (if you cannot see Plugins, your organization may have turned it off). **If you use only Desktop's Code tab, copying into `.claude/skills/` is not needed** (the skills installed here are read in the Code tab too).
- **Claude Code (stand-alone in a terminal)**: extract the zips and put the folders as they are into `~/.claude/skills/`.
- If a skill of the same name is installed in two places, the older one may be used. When you reinstall, update both or delete one.

## 5. Use it from another PC (route ②, optional)

These are the steps for using VASSAL from a coding agent on another PC (such as an AI server). Ordinary installation does not need them.

### How it connects

What you use here is not the CLI but **a connection to the MCP server**. The CLI works only inside the PC that runs VASSAL.

```
Another PC (agent)  ── HTTP (Streamable HTTP) ──▶  The PC that runs VASSAL
                       http://<IP>:8765/mcp          MCP server ─ 127.0.0.1 ─▶ bridge ─▶ VASSAL Player
                       Authorization: Bearer <token>
```

- On the **PC that runs VASSAL**, make the MCP server listen on HTTP as well (steps 5-1 to 5-4). You turn the listening on in the settings of the Claude Desktop extension (step 3). It is open only while Claude Desktop is running, and closes when you quit it. Claude Desktop starts and stops the MCP server (this beta does not describe how to start it by hand). Claude Desktop itself keeps connecting inside this PC (stdio) as before.
- On the **other PC**, give the MCP client the URL to connect to and the token (step 5-5).
- The traffic is not encrypted (plain text). Use it only inside a LAN you trust. Anyone who knows the token can move pieces.

The following are the steps on the **Windows** PC that runs VASSAL. They assume that step 1 above (the extension in VASSAL) and step 3 (the .mcpb extension) are done.

**[Windows] Step 5-1. Decide the token**

Make a random string of 24 or more characters. In PowerShell:

```powershell
$b = New-Object byte[] 24
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
($b | ForEach-Object { $_.ToString('x2') }) -join ''
```

Note down the 48 characters shown, for example in Notepad (you use them in the next step and when you configure the other PC). **Do not paste them into a chat or to Claude.**

**[Windows] Step 5-2. Turn on HTTP listening in the extension's settings**

1. Find this PC's LAN IP. Run `ipconfig` in PowerShell and note the "IPv4 Address" of the network you use (for example `192.168.1.2`).
2. Open Claude Desktop's Settings → Extensions → `MCP Bridge for VASSAL` → Settings, and fill in the following:
   - `Also listen over HTTP (to use it from another PC)`: on
   - `HTTP listen IP`: the IP you found above (`0.0.0.0` cannot be used)
   - `HTTP token (24 or more characters)`: the string from step 5-1
   - `HTTP port`: only if you want to change it (default 8765)
3. Quit Claude Desktop completely, including from the system tray icon, and start it again. You need this every time you change the settings.
4. Check that the listening port is open. In PowerShell:

   ```powershell
   Get-NetTCPConnection -LocalPort 8765 -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess
   ```

   If `LocalAddress` shows the IP you noted in 5-2 (1), it is open. Claude Desktop starts the extension twice, so you may see two processes, but only one of them holds the port (if the one holding it ends first, the other takes over within about 15 seconds).
5. If nothing is shown (the token is shorter than 24 characters, the port is in use, and so on), Claude Desktop's tools still work. The reason is written in the extension's own log, `%LOCALAPPDATA%\Claude\Logs\mcp-server-MCP Bridge for VASSAL.log`.

**[Windows] Step 5-3. Open the firewall**

Allow inbound traffic to that port from the other PC's IP **only**. In a PowerShell opened **as administrator** (right-click PowerShell in the Start menu → Run as administrator):

```powershell
New-NetFirewallRule -DisplayName "MCP Bridge for VASSAL (HTTP)" -Direction Inbound -Protocol TCP -LocalPort 8765 -RemoteAddress <the other PC's IP> -Action Allow -Profile Private
```

- It fails if you are not an administrator.
- `-Profile Private` works only when the network type is "Private". Check `NetworkCategory` with `Get-NetConnectionProfile` (if it is "Public", the rule has no effect).
- You can remove it when you are done: `Remove-NetFirewallRule -DisplayName "MCP Bridge for VASSAL (HTTP)"`

**[Windows] Step 5-4. Check the connection (from this PC, and from the other PC)**

Pass the JSON through a file (if you give it to `curl.exe` directly, the `"` characters are lost). First, on **this PC's PowerShell**, check from inside this PC.

```powershell
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}' | Set-Content -Encoding ascii init.json
curl.exe -i -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" --data-binary "@init.json" http://<this PC's IP>:8765/mcp
```

If you get `HTTP/1.1 200 OK` and a `serverInfo`, the MCP server is listening (401 means the token is wrong). Delete `init.json` after checking.

Next, send the same thing from the **other PC** (Windows). Here too, write the JSON to a file (`call.json`) and pass it with `--data-binary`.

```powershell
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}' | Set-Content -Encoding ascii call.json
curl.exe -i -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" --data-binary "@call.json" http://<this PC's IP>:8765/mcp
Remove-Item call.json
```

If this also gives `200 OK`, the firewall is open too. If it does not connect, go back to step 5-3 (the other PC's IP and the network type).

**[Windows] Step 5-5. Configure the client on the other PC**

Give the MCP client (the coding agent) these two things:

- The URL to connect to (Streamable HTTP): `http://<this PC's IP>:8765/mcp`
- The header: `Authorization: Bearer <token>`

For Claude Code the form is something like `claude mcp add --transport http mcp-bridge-for-vassal http://<IP>:8765/mcp --header "Authorization: Bearer <token>"`, but **we have not confirmed this form on a real machine** (it may differ by Claude Code version). Please tell us the client's name and version and what you set.

## 6. Check that it works

Do this last, whichever way you chose. With a module open in VASSAL Player:

- **① From the Claude Desktop chat**: talk to Claude.
  - "Tell me about the module that is open now."
  - "Show me the list of maps."
  - "Take a picture of (a map name)."
- **③ From Claude Code (the CLI)**: ask Claude Code to "run `vassal-mcp-cli ping`", then "show me the list of maps with `vassal-mcp-cli maps`".
- **② From another PC**: first the checks in step 5-4 (`200 OK` from both PCs), then, from the coding agent, list the tools and call `vassal_get_module_info`.

At first, try only reading, which does not change the state of the game. Moving pieces is possible too, but this is a beta. **Do not try it on an important saved game** (Undo can bring things back, but just in case).

## If something goes wrong

- First, ask Claude: paste the symptom as it is (the error text, the output of `vassal-mcp-cli ping`, a screenshot) and ask. If you installed the skills in step 4, Claude can answer using this tool's knowledge, including how to check when it does not connect.
- No connection: look at the output of `vassal-mcp-cli ping` from step 2. If you run more than one VASSAL, it says `ambiguous_bridge` (run only one, or choose with `--pid`).
- Claude shows no `vassal_*` tools: check that you quit Claude Desktop completely and started it again, and that Settings → Extensions has `MCP Bridge for VASSAL` (if you registered it by hand, also check the JSON syntax of the settings file).
- A list result says it is partial (`truncated`, or `[一部…]` in the Japanese output): the list was cut at a count limit. The output shows how to continue (`--offset`). If you only want the count, `--group-by` is available.
- Tool results and CLI output are in Japanese only for now (more languages are planned).

## What we would like to hear

Please tell us whether you could install it (and if not, at which step and what was shown), and the following. Contact: https://github.com/iriyak/mcp-bridge-for-vassal/issues

- The contents of `BUILD-INFO.txt` (the first line and the commit)
- Your OS version (Windows build / macOS version, and Apple Silicon or Intel)
- The output of `vassal-mcp-cli ping` and `vassal-mcp-cli info`
- Which way you used it (the Claude Desktop chat / the CLI from Claude Code / HTTP from another PC)
- If needed, `errorLog-3.8.x` from VASSAL's settings folder (x = the VASSAL version you use)

The bridge listens only on 127.0.0.1 (inside your own PC), and cannot talk without a passphrase (token) made at each start. It has no feature that communicates outward (only when you turn on "also listen on HTTP" in the extension's settings, as in step 5, does the MCP server accept connections from the LAN).

## Uninstalling

1. Delete `vassal-mcp-bridge.vmdx` from VASSAL's `plugins` folder (**[Windows]** `%APPDATA%\VASSAL\plugins`).
2. Remove `MCP Bridge for VASSAL` from Claude Desktop's Settings → Extensions. If you registered it by hand, delete the `mcp-bridge-for-vassal` entry in `claude_desktop_config.json` (for Claude Code, `claude mcp remove mcp-bridge-for-vassal`) and restart Claude Desktop.
3. (If you put the CLI on your PATH) **[Windows]** Delete the folder `%LOCALAPPDATA%\Programs\vassal-mcp` and remove the same path from your user environment variable Path.
4. (If you installed the skills) Delete the skills from the Plugins screen. For those you put in `~/.claude/skills/`, delete their folders.
5. (If you used HTTP) **[Windows]** Remove the firewall rule: `Remove-NetFirewallRule -DisplayName "MCP Bridge for VASSAL (HTTP)"` (in an administrator PowerShell).
6. Delete this folder.
7. (Optional) Delete `mcp-bridge`, `mcp-journal` and `mcp-screenshots` in VASSAL's settings folder.

## License

MIT License. See the bundled `LICENSE`. Third-party components (VASSAL, the MCP SDK, zod, the Bun runtime and so on) and their licenses are listed in the bundled `THIRD-PARTY-NOTICES.md`.
