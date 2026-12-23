# Onda Wiki

Onda is a desktop app that brings your music services together in one player, with immersive visuals, lyrics, stats and a phone remote.

This wiki covers how to **connect AI assistants** to Onda and how to **build plugins** for it.

## AI assistants

Let Claude, Cursor and other assistants control the player and analyze your listening habits: [AI assistants (MCP)](AI-Assistants). Technical details are in the [MCP reference](MCP-Reference).

## Plugins

Plugins are small JavaScript modules that extend Onda. A plugin can:

| What | How | Where it shows up |
|---|---|---|
| Add an action | `ctx.ui.addAction` | Actions menu (the arrow next to the settings gear) and the command palette (Ctrl+K). The user decides whether to pin it to the top bar |
| Open its own window | `ctx.ui.openWindow` + `renderWindow` | A separate window, like the miniplayer, that can stay on top of everything, including the player |
| Change how a service looks | `ctx.sources.addStyle` | The service's page (e.g. a pink YouTube Music). CSS only |
| Add a visual scene | `ctx.scenes.register` | The scene list in Immersive Mode |
| Add a floating widget | `ctx.ui.addOverlayWidget` | Over Onda's interface (not over the service's player) |
| Read what is playing | `ctx.getSnapshot`, `ctx.onSnapshot`, `ctx.onTrackChange` | — |
| React to the audio | `ctx.onAudioFrame` | Bass, mids, treble, beat and spectrum in real time |
| Control playback | `ctx.playback` | Play/pause, next, previous, seek, volume |
| Save preferences | `ctx.storage` | Isolated per plugin |
| Show quick messages | `ctx.ui.showToast` | A toast at the bottom |

## Start building

1. [Getting started](Getting-Started): build and install your first plugin.
2. [Manifest](Manifest): the `manifest.json` fields.
3. [API reference](API-Reference): everything on `ctx`.
4. Guides: [Plugin windows](Plugin-Windows), [Styling services](Styling-Services), [Visual scenes](Visual-Scenes).
5. [One-click install](One-Click-Install): share your plugin with an `onda://` link.
6. [Limits and security](Limits-and-Security).
7. [Examples](Examples).
