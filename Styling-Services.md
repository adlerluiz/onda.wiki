# Styling services

A plugin can change how a music service's page looks inside Onda, with CSS.

```js
const removeStyle = await ctx.sources.addStyle({
  id: 'background',
  provider: 'youtube-music',
  css: 'body { background: #ff8fc8 !important; }',
});

removeStyle(); // takes it off
```

Requires `"sources"` in the manifest's `permissions`.

## Rules

- **CSS only, never JavaScript.** The service's page runs with the user's account signed in, so plugins can't run code there.
- The CSS comes back by itself when the page reloads or navigates.
- Calling again with the same `id` replaces that CSS.
- Up to 64 KB per style.
- Turning the plugin off or removing it removes all of its CSS right away.

## Providers

`youtube-music`, `youtube`, `spotify`, `apple-music`, `amazon-music`, `tidal`, `deezer`, `qobuz`, `soundcloud`.

## Tips

- Sites use `!important` and many layers with their own colors. Use `!important` too, and style the containers as well as `body`.
- Prefer `background: none` or `opacity: 0` over `display: none`, which can break the page layout.
- Use the browser's dev tools on the service's website to find the selectors. They can change when the service updates its site.

See the [pink YouTube Music example](Examples).
