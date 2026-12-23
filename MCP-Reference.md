# MCP reference

Technical details of Onda's MCP server. To connect an assistant, see [AI assistants (MCP)](AI-Assistants).

## Protocol

- Transports: **Streamable HTTP** (JSON-RPC 2.0 over `POST /mcp`, JSON responses, no SSE) and **stdio** (`onda --mcp`)
- Protocol versions: `2025-06-18`, `2025-03-26`, `2024-11-05`
- Preferred port: `48721`. If it is taken, Onda picks another one and shows it in the settings

The access token is stored in `settings.json` and stays the same between restarts. It is separate from the phone pairing token, which changes every time the app starts.

In stdio mode Onda opens no window: it forwards each message to the running app, reading the port and token from its settings. If the app is closed, it is started automatically. The MCP server still has to be turned on.

## Tools

| Tool | Type | Parameters and behavior |
|---|---|---|
| `get_now_playing` | read | Current track, status, position (interpolated), volume, shuffle/repeat, provider, scene and sleep timer. Optional `includeLyrics` |
| `get_queue` | read | Queue of the active provider. `limit` 1–200, default 50 |
| `playback_control` | action | `action`: `play`, `pause`, `toggle`, `next`, `previous`, `seek` (`positionMs`), `set_volume` (`volume` 0.0–1.0), `toggle_shuffle`, `cycle_repeat`, `toggle_like`. `play` and `pause` are idempotent |
| `set_sleep_timer` | action | Pauses playback after `minutes` (up to 1440). `0` cancels; a new timer replaces the current one |
| `list_providers` | read | Providers, which one is active/default and whether the user is signed in |
| `select_provider` | action | Switches the active provider |
| `search_tracks` | read | `query`, `limit` 1–25, default 10. Returns id, title, artist, album and duration. Works with YouTube Music, YouTube, Spotify, Apple Music and SoundCloud |
| `play_track` | action | `id` and `provider` from the search result. `started` tells whether it actually started |
| `list_scenes` | read | Immersive Mode scenes and the active one |
| `select_scene` | action | Switches the scene (`sceneId`) |
| `get_listening_stats` | read | Totals, streak, top tracks/artists, activity by hour/weekday and by provider, loyal artists, most skipped tracks and recent plays. `days`: `0` today, `7`, `30`; omitted = all time. Optional `provider` and `recentLimit` |
| `get_listening_insights` | read | Summary for writing an analysis: change vs. the previous period, times of day, artists, skipped tracks, discoveries and sources, with a low-data warning and writing guidelines. `days`: `0` today, `7` (default) or `30`. Optional `provider` |
| `save_listening_insight` | action | Saves the analysis: `text` up to 4000 characters, `days`, optional `provider`. The 20 most recent are kept |

Execution errors (invalid argument, unknown provider…) come back as a result with `isError: true` and a message the model can read.

No destructive tools are exposed: telemetry can't be deleted or exported over MCP, and saved insights can only be deleted in the app.

## Security

- **Off by default.** The user turns it on in the settings.
- A **bearer token** is required and compared in constant time. The phone pairing token does not work for MCP.
- Requests with an `Origin` header other than `localhost`, `127.0.0.1` or `[::1]` are rejected, as protection against DNS rebinding and malicious web pages.
- The server listens on `0.0.0.0`, on the same port as the phone remote. Anyone on the local network with the token can use it; without the token, they get a `401`.
- Traffic is plain HTTP, with no TLS, like the rest of Onda's local API. Prefer `127.0.0.1` on the machine where Onda is running.

## Working on the server

The code is in the desktop repository:

| File | What it has |
|---|---|
| `src-tauri/src/remote/mcp.rs` | Logic and tools |
| `src-tauri/src/remote/server.rs` | The `/mcp` route |
| `src-tauri/src/mcp_stdio.rs` | stdio mode |

```bash
# unit tests + endpoint integration tests (starts the server on an ephemeral port)
cargo test --manifest-path src-tauri/Cargo.toml --lib

# search and playback on the real sites (run it from time to time: the sites change)
npm run check:providers

# inspect with the official MCP Inspector
npx @modelcontextprotocol/inspector
#   Transport: Streamable HTTP | URL: http://127.0.0.1:48721/mcp
#   Header: Authorization = Bearer <token>
```

To add a tool, declare it in `tool_definitions()`, handle it in `run_tool()` and add a test in `mcp.rs`. The mobile app API (`API_VERSION`) is not affected: MCP is a separate surface.
