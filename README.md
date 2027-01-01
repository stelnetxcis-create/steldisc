<p align="center">
  <img src="assets/brand/banner.svg" alt="steldisc" width="100%">
</p>

Small, zero-dependency Discord REST API v10 MCP server written in [Stelc](https://github.com/stelnetxcis-create/stelc) (`0.0.28`).

One binary supports both **local (`stdio`)** and **hosted (`--http`)** modes. It speaks MCP `2026-07-28` natively (stateless, poolable, no adapter) and also supports legacy `2025-11-25` (`initialize` and the `MCP-Protocol-Version` header).

Outbound HTTPS uses the host `curl` binary (Schannel on Windows, system TLS on macOS/Linux) with the bot token passed strictly over `curl -K -` on stdin, never on the command line or on disk.

<img src="assets/brand/start.svg" alt="Quick start" width="100%">

Requires Stelc 0.0.28 or newer and `curl`.

```sh
git clone https://github.com/stelnetxcis-create/steldisc
cd steldisc
stelc test
stelc build
```

<img src="assets/brand/config.svg" alt="Configuration" width="100%">

| Variable | Required | Description |
| --- | --- | --- |
| `DISCORD_BOT_TOKEN` | Yes (or `_FILE`) | Discord bot token. |
| `DISCORD_BOT_TOKEN_FILE` | No | Path to a file containing the bot token. |
| `DISCORD_GUILDS` | No | Comma-separated `<guild_id>[:readonly\|message\|admin]` list. Unset = all bot guilds at `readonly`. |
| `DISCORD_HTTP_TOKEN` | Non-loopback `--http` | Bearer token required on `POST /mcp` in `--http` mode. |
| `DISCORD_HTTP_TOKEN_FILE` | No | Path to a file containing `DISCORD_HTTP_TOKEN`. |
| `DISCORD_API_BASE` | No | API base URL (default `https://discord.com/api/v10`). |
| `DISCORD_CURL_BIN` | No | Path to `curl` (default `C:\Windows\System32\curl.exe` on Windows, `curl` elsewhere). |

### `DISCORD_GUILDS`

- **Default tier:** Omitting `:tier` (or leaving `DISCORD_GUILDS` unset) defaults to `readonly`.
- **Single guild:** When exactly 1 guild is listed, `guild_id` defaults to it automatically on guild-scoped tools.
- **Multiple guilds:** `guild_id` is required on guild-scoped tools (call `list_guilds` for names and tiers). Each guild enforces its own tier; `tools/list` exposes the highest configured tier.
- **Channel & DM isolation:** Channel tools resolve and cache `channel_id -> guild_id` via `GET /channels/{id}`. Unlisted guilds and DMs are rejected.
- **Fail-closed:** Duplicate guild IDs, invalid snowflakes, and unknown tiers exit `1`.

Examples:

```sh
DISCORD_GUILDS="111111111111111111:admin"
DISCORD_GUILDS="111111111111111111:readonly,222222222222222222:readonly"
DISCORD_GUILDS="111111111111111111:readonly,222222222222222222:message"
```

Always pair this with least-privilege Discord bot role permissions on the server itself.

<img src="assets/brand/tools.svg" alt="Tools" width="100%">

Every tool includes MCP `annotations` (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).

| Tier | Tools |
| --- | --- |
| `readonly` | `list_guilds`, `list_channels`, `list_threads`, `search_messages`, `read_messages`, `list_members`, `list_emojis`, `list_reactions`, `read_attachment` (inline text, max 256 KiB) |
| `message` | All `readonly` tools + `send_message` (text only, no `@everyone`/role pings), `create_thread`, `edit_message`, `react` (`add` / `remove`) |
| `admin` | All `message` tools + `delete_message`, `request` (scoped to `/guilds/{id}/...`, `/channels/{id}/...`, `GET /users/@me`, `GET /users/{id}`), `mention_everyone`, and local `file_paths` / `save_path` (**stdio mode only**) |

`request` is `admin`-only because `GET /guilds/{id}/webhooks` and `/channels/{id}/webhooks` return webhook tokens.

<img src="assets/brand/build.svg" alt="Build & test" width="100%">

```sh
stelc check
stelc lint
stelc test
stelc build steldisc.main -o steldisc
```

<img src="assets/brand/usage.svg" alt="Usage" width="100%">

### Local mode (`stdio`)

Add an entry under `mcp.servers` in `opencode.jsonc`:

```jsonc
"my_discord": {
  "type": "local",
  "protocol": "2026-07-28",
  "pool": true,
  "cwd": "~",
  "command": ["/path/to/steldisc"],
  "environment": {
    "DISCORD_BOT_TOKEN_FILE": "/path/to/discord.token",
    "DISCORD_GUILDS": "<guild-id>:readonly"
  }
}
```

### Hosted mode (`--http`)

Runs a stateless HTTP/1.1 server exposing `POST /mcp` and `GET /healthz`. Local disk file uploads and `save_path` are always disabled in HTTP mode. Terminate TLS in front of it with a reverse proxy (e.g. Cloudflare Tunnel/Access, Caddy, or nginx).

```sh
DISCORD_BOT_TOKEN_FILE=/etc/steldisc/bot.token \
DISCORD_HTTP_TOKEN_FILE=/etc/steldisc/http.token \
DISCORD_GUILDS="<guild-1>:readonly,<guild-2>:readonly" \
./steldisc --http 127.0.0.1:8080
```

To expose it to a team in OpenCode Console, add the public `https://.../mcp` URL under **Admin > MCP > Connect** as a custom MCP server with a workspace key (`Bearer` matching `DISCORD_HTTP_TOKEN`, or Cloudflare Access headers).

<img src="assets/brand/license.svg" alt="License" width="100%">

[MIT](LICENSE)
