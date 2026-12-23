# One-click install

Onda registers the `onda://` link scheme. A link on any web page can install your plugin.

```text
onda://plugins/install?url=https://your-site.com/my-plugin/manifest.json
```

Encode the `url` parameter when building the link:

```js
const link = 'onda://plugins/install?url=' +
  encodeURIComponent('https://your-site.com/my-plugin/manifest.json');
```

```html
<a href="onda://plugins/install?url=https%3A%2F%2Fyour-site.com%2Fmy-plugin%2Fmanifest.json">
  Install in Onda
</a>
```

## What happens

1. Onda opens, or comes to the front if it is already open.
2. It downloads `manifest.json` and the entry file.
3. It shows a confirmation with the name, version, author, the site it came from and the permissions.
4. **Nothing is installed until the user clicks Install.** If the plugin is already installed, the dialog becomes "Update" and shows both versions.

## Publishing rules

- **https only.** `http`, `file` and other schemes are refused.
- No redirects: the URL must point straight at the file.
- The entry file must be on the same site, in the same folder as `manifest.json`.
- `manifest.json` up to 64 KB, entry file up to 2 MB.
- The address can't contain a user name or password.

GitHub Pages works well: publish the plugin folder and link to its `manifest.json`.
