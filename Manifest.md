# Manifest

Every plugin has a `manifest.json` next to its entry file.

```json
{
  "id": "my-plugin",
  "name": "My plugin",
  "version": "1.0.0",
  "author": "You",
  "description": "What it does, in one sentence.",
  "entry": "index.js",
  "permissions": ["ui", "playback", "audio", "storage", "scenes", "sources"]
}
```

| Field | Required | Description |
|---|---|---|
| `id` | yes | Letters, digits, `.`, `_` or `-`. Unique among installed plugins. Installing a plugin with an `id` that already exists updates it |
| `name` | yes | Name shown in Settings, in the actions menu and in the install dialog |
| `version` | yes | Shown to the user. The install dialog shows "from → to" when updating |
| `entry` | yes | The JavaScript file name, in the same folder. No subfolders |
| `author` | no | Shown in Settings and in the install dialog |
| `description` | no | Shown in Settings and in the install dialog |
| `permissions` | no | What the plugin uses. See below |

## Permissions

| Permission | Meaning | Shown to the user as |
|---|---|---|
| `playback` | Uses `ctx.playback` | Control playback |
| `audio` | Uses `ctx.onAudioFrame` | Listen to the audio for visuals |
| `ui` | Adds actions, widgets or windows | Add actions and windows |
| `scenes` | Registers visual scenes | Create visual scenes |
| `storage` | Uses `ctx.storage` | Save preferences |
| `sources` | Adds CSS to service pages | Change how the services' pages look |

Today only **`sources`** is enforced: without it, `ctx.sources.addStyle` is refused. The others tell the user what your plugin does and are listed before a [one-click install](One-Click-Install). Declare everything your plugin uses.
