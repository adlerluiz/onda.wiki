# Getting started

A plugin is a folder with two files:

```text
my-plugin/
├── manifest.json
└── index.js
```

**One JavaScript file only.** Onda installs just `manifest.json` and the entry file, and runs the code as an isolated module. Importing another file from the folder does not work: everything has to live in `index.js`.

## 1. The manifest

```json
{
  "id": "my-plugin",
  "name": "My plugin",
  "version": "1.0.0",
  "author": "You",
  "description": "What it does, in one sentence.",
  "entry": "index.js",
  "permissions": ["ui", "playback"]
}
```

See [Manifest](Manifest) for every field.

## 2. The code

```js
const ICON = '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/></svg>';

export function activate(ctx) {
  ctx.ui.addAction({
    id: 'say-title',
    title: 'Show current track',
    iconSvg: ICON,
    onClick: () => {
      const track = ctx.getSnapshot()?.track;
      ctx.ui.showToast(track ? `${track.title} — ${track.artist}` : 'Nothing playing');
    },
  });
}

export function deactivate() {
  // Optional. Everything registered through ctx is removed automatically.
}
```

The module exports:

- `activate(ctx)` (**required**): runs when the plugin is turned on, and every time Onda starts.
- `deactivate()` (optional): runs when the plugin is turned off.
- `renderWindow(ctx)` (optional): the content of windows opened with `ctx.ui.openWindow`. See [Plugin windows](Plugin-Windows).

Named exports or `export default { activate, deactivate, renderWindow }` both work.

## 3. Install it

1. Open **Settings → Plugins**.
2. Click **Install from folder** and pick your plugin's folder.
3. Your action now shows in the actions menu (the arrow next to the settings gear) and in Ctrl+K.

Installed plugins live in `%APPDATA%\app.playonda\plugins\<id>\`.

- Turn plugins on and off from the same screen. **Turning a plugin off or removing it undoes everything it added**: actions, widgets, scenes, windows and CSS on service pages.
- Installing again with the same `id` updates the plugin and turns it back on if it was off.
- To share your plugin with others, see [One-click install](One-Click-Install).

## Next

- [API reference](API-Reference)
- [Examples](Examples)
