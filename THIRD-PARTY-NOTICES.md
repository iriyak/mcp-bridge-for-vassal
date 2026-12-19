# Third-party notices

MCP Bridge for VASSAL is released under the MIT License (see `LICENSE`).
The distribution contains or is built against the following third-party software.

| Component | Where | License | Note |
|---|---|---|---|
| VASSAL (Vassal Engine) | The bridge (`.vmdx`) is compiled against VASSAL's classes and runs inside VASSAL Player. VASSAL itself is **not** included in the download. | GNU LGPL 2.1 | Source tree's `LICENSE` read 2026-12-19. https://vassalengine.org/ |
| `@modelcontextprotocol/server` 2.4.0 (MCP TypeScript SDK) | Bundled in `vassal-mcp-server.exe` and `vassal-mcp-cli.exe` | Apache-2.0 | Its package ships a `LICENSE` and no `NOTICE` file. Full text: https://www.apache.org/licenses/LICENSE-2.0 |
| `zod` 4.6.7 | Bundled in both executables | MIT | |
| Bun runtime 1.5.0 | Both executables are produced with `bun build --compile`, so they embed the Bun runtime | MIT (Bun itself), plus the licenses of the components Bun links or embeds (see below) | https://bun.com/docs/project/licensing |

## Bun runtime: what it embeds

`vassal-mcp-server.exe` and `vassal-mcp-cli.exe` contain the Bun runtime (Bun 1.5.0, per `BUILD-INFO.txt`).
Bun's own licensing page lists what Bun links or embeds. The summary below is taken from that page (read 2026-12-19, which describes the current Bun docs and may differ in detail from 1.5.0):

- **Bun itself:** MIT.
- **JavaScriptCore and WebKit (statically linked), WebCore files:** LGPL-2.
- **tinycc:** LGPL-2.1.
- **Others, as listed on that page:** BoringSSL (several licenses), lol-html (BSD-3-Clause), simdutf and uSockets (Apache-2.0), ICU (ICU license), SQLite (public domain), and many MIT- or BSD-licensed libraries.
- **Embedded npm polyfills** (about two dozen packages such as `buffer`, `events`, `url`): MIT.
- **Embedded type declarations:** `@types/node` and `undici-types` (MIT), `expect-type` (Apache-2.0), parts of `jest-mock` (MIT).

For the full list with each license and for the corresponding source code, including the `oven-sh/webkit` fork that Bun's page describes for relinking, see:

- https://bun.com/docs/project/licensing
- https://github.com/oven-sh/bun

## The VASSAL name and game modules

"VASSAL" is the name of a third-party project. This project is not part of VASSAL and is not endorsed by it.
Game modules and their artwork belong to their publishers; none are included in this download.
