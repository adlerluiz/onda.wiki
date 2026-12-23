# Visual scenes

A plugin can add a scene to Immersive Mode.

```js
export function activate(ctx) {
  ctx.scenes.register(
    {
      id: 'my-scene',
      name: 'My scene',
      description: 'What it shows.',
      requiresAudioFft: true,
      window: { mode: 'standard', decorations: false, transparent: false, alwaysOnTop: false },
      paramsSchema: [],
    },
    () => {
      let canvas, g, level = 0;
      return {
        mount(container, state) {
          canvas = document.createElement('canvas');
          canvas.style.cssText = 'width:100%;height:100%;display:block';
          container.appendChild(canvas);
          g = canvas.getContext('2d');
        },
        onStateChange(state) {},
        onAudioFrame(frame) {
          level = frame.bass;
          const { width: w, height: h } = canvas;
          g.fillStyle = '#05060a';
          g.fillRect(0, 0, w, h);
          g.fillStyle = '#ff4d94';
          g.beginPath();
          g.arc(w / 2, h / 2, Math.min(w, h) * (0.1 + level * 0.2), 0, Math.PI * 2);
          g.fill();
        },
        onResize(width, height) {
          canvas.width = width;
          canvas.height = height;
        },
        destroy() { canvas.remove(); },
      };
    },
  );
}
```

## The scene object

| Method | When |
|---|---|
| `mount(container, state)` | The scene is shown. Create your canvas here |
| `onStateChange(state)` | The track or playback state changes |
| `onAudioFrame(frame)` | Every audio frame: `{ rms, bass, mid, treble, isBeat, bins, timestamp }` |
| `onResize(width, height)` | The area changes size |
| `destroy()` | The scene is closed. Remove what you created |

Keep the scene `id` stable across versions: users who picked your scene lose it if the `id` changes.
