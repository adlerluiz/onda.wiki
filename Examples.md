# Examples

Both examples live in the [`plugins-example`](../tree/main/plugins-example) folder of the repository.

## Audio HUD & Minimal Pulse (`plugins-example/onda-audio-hud`)

- An action that opens the **Audio HUD** in its own window: bass, mids, treble and beat meters, plus play/pause and next.
- The window is always on top, so it stays visible over the player.
- Registers the **Minimal Pulse** scene in Immersive Mode: a 2D spectrum ring with a bass-reactive core.

Shows: `addAction`, `openWindow`, `renderWindow`, `onAudioFrame`, `onSnapshot`, `playback`, `scenes.register`.

## Test: Pink YouTube Music (`plugins-example/onda-test-pink-ytm`)

- Turns the YouTube Music page background pink.
- An on/off action, with the choice saved in storage.

Shows: `sources.addStyle`, `addAction` with `isActive`, `refreshActions`, `storage`.
