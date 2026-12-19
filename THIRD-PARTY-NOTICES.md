# Third-party notices

MCP Bridge for VASSAL is released under the MIT License (see `LICENSE`).
The distribution contains or is built against the following third-party software.

| Component | Where | License | Note |
|---|---|---|---|
| VASSAL (Vassal Engine) | The bridge (`.vmdx`) is compiled against VASSAL's classes and runs inside VASSAL Player. VASSAL itself is **not** included in the download. | GNU LGPL 2.1 | Source tree's `LICENSE` read 2026-12-19. https://vassalengine.org/ |
| `@modelcontextprotocol/server` 2.4.0 (MCP TypeScript SDK) | Bundled in `vassal-mcp-server.exe` and `vassal-mcp-cli.exe` | Apache-2.0 | Its package ships a `LICENSE` and no `NOTICE` file. Full text: https://www.apache.org/licenses/LICENSE-2.0 |
| `zod` 4.6.7 | Bundled in both executables | MIT | |
| Bun runtime 1.5.0 | Both executables are produced with `bun build --compile`, so they embed the Bun runtime | MIT, plus the licenses of components Bun itself embeds | **[unverified]** Copy the license text that Bun's own repository lists (its `LICENSE.md`) here before the first public release, and check which embedded components need attribution. |

"VASSAL" is the name of a third-party project. This project is not part of VASSAL and is not endorsed by it.
Game modules and their artwork belong to their publishers; none are included in this download.
