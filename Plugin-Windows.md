# Plugin windows

A plugin can open a window of its own, like the miniplayer. It stays visible on top of any Onda screen, **including the service's player**, which widgets can't cover. The user can move it anywhere.

```js
const ICON = '<svg …>…</svg>';

export function activate(ctx) {
  ctx.ui.addAction({
    id: 'open-panel',
    title: 'My panel',
    iconSvg: ICON,
    onClick: () => ctx.ui.openWindow({
      id: 'panel',
      title: 'My panel',
      width: 300,
      height: 170,
      alwaysOnTop: true,
    }),
  });
}

// Content of the window, in the same index.js
export function renderWindow(ctx) {
  const el = document.createElement('div');
  el.style.cssText = 'padding:16px;color:#fff;font:600 14px system-ui';
  ctx.window.root.appendChild(el);
  const stop = ctx.onSnapshot((s) => { el.textContent = s.track?.title ?? '—'; });
  return stop; // cleanup when the window closes
}
```

## Options

| Option | Default | Description |
|---|---|---|
| `id` | — | Letters, digits, `_` or `-`, up to 48 characters. Unique within the plugin |
| `title` | plugin name | Shown in the taskbar |
| `width`, `height` | 320 × 240 | Width 160–1600, height 120–1200 |
| `alwaysOnTop` | `false` | Starts on top of other windows. The user can change it |
| `resizable` | `true` | |

## Behavior

- Opening a window that is already open only brings it to the front.
- `ctx.ui.closeWindow(id)` or `ctx.window.close()` closes it.
- Turning the plugin off or removing it closes all of its windows.
- Inside the window, `ctx` has playback, audio, controls and storage, plus `ctx.window = { id, root, close() }`. Draw into `root`.

## Title bar and dragging

- The window has **no system title bar**, but it shows in the taskbar.
- The user drags it from any point that is not a button, link or form field. Mark other elements with `data-no-drag` to stop them from dragging the window.
- On hover, Onda shows **always on top** and **close** buttons in the top-right corner, like the miniplayer. **Keep about 60 px free there.**
