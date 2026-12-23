# AI assistants (MCP)

Connect Claude, Cursor or any other assistant that supports **MCP (Model Context Protocol)** to Onda. The assistant can then see what is playing, control the player, find and play songs, and analyze your listening habits.

The server runs on your own machine, inside Onda, and is off by default.

## 1. Turn it on

1. In Onda, open **Settings → AI assistants**.
2. Turn on **MCP server for AI assistants**.

A card appears with the server address, the access token and the command.

## 2. Choose how to connect

| | stdio (command) | HTTP (address) |
|---|---|---|
| How it works | The assistant opens Onda as a program | The assistant calls Onda's local address |
| Token | Not needed in the assistant | Required |
| If Onda is closed | Opens by itself | Doesn't respond until you open Onda |
| Button in Onda | **Copy configuration (stdio)** | **Copy configuration (HTTP)** |
| Use it with | Claude Desktop and other assistants that launch a program | Cursor, Antigravity, VS Code, Claude Code |

Not sure? Use **stdio** if your assistant supports it: there is no token to paste and the port doesn't matter.

## 3. Add it to your assistant

Click the button in Onda and paste the result into your assistant's MCP configuration. The button already fills in the right path, address and token.

### Claude Desktop

1. Open **Settings → Developer → Edit Config**.
2. Paste the **stdio** configuration into the file. If it already has an `mcpServers` section, add only the `onda` entry to it.
3. Restart Claude Desktop.

```json
{
  "mcpServers": {
    "onda": {
      "command": "<path to the Onda executable>",
      "args": ["--mcp"]
    }
  }
}
```

### Cursor, Antigravity and similar

```json
{
  "mcpServers": {
    "onda": {
      "url": "http://127.0.0.1:48721/mcp",
      "headers": { "Authorization": "Bearer onda_mcp_xxxxxxxx" }
    }
  }
}
```

The name of the file and its fields can vary between assistants. If this format is not accepted, check your assistant's MCP documentation.

### Claude Code

```bash
claude mcp add --transport http onda http://127.0.0.1:48721/mcp \
  --header "Authorization: Bearer onda_mcp_xxxxxxxx"
```

## 4. Try it

Ask your assistant:

- *"What is playing in Onda?"*
- *"Find One More Time by Daft Punk in Onda and play it."*
- *"Pause the music in 30 minutes."*
- *"Which artists did I listen to most this week?"*
- *"Analyze my listening habits from the last 30 days in Onda and save the insight in the app."*

The last one shows up in the **AI insights** card on Onda's stats page.

## What the assistant can do

| Tool | What it does |
|---|---|
| `get_now_playing` | Current track, position, volume, service and scene. Can include the lyrics |
| `get_queue` | The queue of the active service |
| `playback_control` | Play, pause, next, previous, seek, volume, shuffle, repeat and like |
| `set_sleep_timer` | Pauses the music after some minutes; `0` cancels |
| `list_providers` / `select_provider` | Lists the music services and switches between them |
| `search_tracks` / `play_track` | Finds a song and plays it. Search works with YouTube Music, YouTube, Spotify, Apple Music and SoundCloud |
| `list_scenes` / `select_scene` | Lists and switches the Immersive Mode scenes |
| `get_listening_stats` | Totals, top tracks and artists, times of day, streaks and more |
| `get_listening_insights` | A summary ready for the assistant to write an analysis |
| `save_listening_insight` | Saves that analysis in Onda. The 20 most recent are kept |

The assistant can't delete or export your listening history.

## Something not working?

| What you see | What to do |
|---|---|
| "MCP server is disabled" | Turn it on in **Settings → AI assistants** |
| The token is rejected (`401`) | The token was replaced. Copy the configuration again and paste it into the assistant |
| Can't connect over HTTP | Check that Onda is open and that the address matches the one in Onda. The port is usually `48721`, but changes if that one is taken |
| The assistant doesn't list Onda | Restart the assistant after changing its configuration |

To test the HTTP address without an assistant, replace `$TOKEN` with your token:

```bash
curl -s http://127.0.0.1:48721/mcp \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_now_playing","arguments":{}}}'
```

## Keep your token private

Anyone on your network who has the token can control the player and read your listening history. Don't post it in screenshots, issues or public repositories.

If it leaks, generate a new one with the button next to the token in Onda. The old one stops working immediately, and you need to update the assistants connected over HTTP.

What the assistant reads from Onda is sent to the company behind that assistant, under its own privacy policy.

## For developers

Tool parameters, protocol versions, security details and how to add a tool are in the [MCP reference](MCP-Reference).
