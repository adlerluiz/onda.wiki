# API reference

`activate(ctx)` and `renderWindow(ctx)` receive the plugin context, `ctx`.

Every function that subscribes to something (`onSnapshot`, `onTrackChange`, `onAudioFrame`) returns a function that stops listening. When the plugin is turned off, Onda calls them for you.

## Plugin info

- `ctx.pluginId`: the plugin `id` from the manifest.
- `ctx.manifest`: the full manifest.

## What is playing

- `ctx.getSnapshot()`: the current state (track, playback, source, queue…) or `null`.
- `ctx.onSnapshot(cb)`: called on every state change.
- `ctx.onTrackChange(cb)`: called only when the track changes. Receives the `track` (or `null`).

## Audio

- `ctx.onAudioFrame(cb)`: called dozens of times per second with `{ rms, bass, mid, treble, isBeat, bins, timestamp }`. Values go from 0 to 1; `bins` is the spectrum.

## Playback control

`ctx.playback.toggle()`, `next()`, `prev()`, `seek(ms)`, `setVolume(0..1)`. All return a `Promise`.

## Interface (`ctx.ui`)

### `addAction(options)`

```js
ctx.ui.addAction({
  id: 'open',                // unique within the plugin
  title: 'My panel',
  iconSvg: '<svg …>…</svg>', // 15×15, use currentColor
  keywords: 'panel hud',     // extra search terms for Ctrl+K
  isActive: () => isOpen,    // optional: shows an on/off state
  onClick: () => { … },
});
```

- The action shows in the actions menu (with the plugin name next to it) and in Ctrl+K, in the Plugins group.
- **It never goes straight to the top bar.** The bar holds at most 3 actions, and the user pins them with the pin button in the menu.
- Returns a function that removes the action.
- `addHeaderButton` is the old name and works the same.

### `refreshActions()`

Call it when the value returned by an action's `isActive` changes, so the bar, menu and palette show the new state.

### `openWindow(options)` / `closeWindow(id)`

Opens a window of the plugin's own. See [Plugin windows](Plugin-Windows).

### `addOverlayWidget(id, elementOrHtml)`

Draws over Onda's interface. It **does not** cover the service's player, which is a separate native view. To stay visible over the player, use a [window](Plugin-Windows).

### `showToast(message)`

Shows a short message at the bottom.

## Plugin window (`ctx.window`)

Only exists inside `renderWindow(ctx)`: `{ id, root, close() }`. See [Plugin windows](Plugin-Windows).

## Visual scenes (`ctx.scenes`)

- `register(manifest, factory)`: adds a scene to Immersive Mode. See [Visual scenes](Visual-Scenes).

## Service pages (`ctx.sources`)

- `addStyle({ id, provider, css })`: adds CSS to a service's page. Requires the `sources` permission. See [Styling services](Styling-Services).

## Storage (`ctx.storage`)

- `get(key)` / `set(key, value)`: any value that can become JSON. Each plugin has its own space.
