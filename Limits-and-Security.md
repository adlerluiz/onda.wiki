# Limits and security

## Trust

Plugin code runs inside Onda with the same access as its interface. **Only install plugins from people you trust.**

The exception is the services' pages (YouTube Music, Spotify…). They run with the user's account signed in, so plugins can only add CSS there, never code.

One-click installs always show where the plugin comes from and what it uses, and never install without the user's confirmation.

## Limits

- One JavaScript file per plugin, with no `import` of other files.
- An error in `activate` turns off only that plugin and is logged to the console. The rest of Onda keeps working.
- Widgets don't show over the service's player. Use a [window](Plugin-Windows).
- The top bar holds at most 3 actions, chosen by the user. Plugins can't pin themselves.
- CSS on service pages: up to 64 KB per style.
- Plugin windows: width 160–1600 and height 120–1200.
