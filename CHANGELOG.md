# Changelog

## 1.1.0, 2026-12-21

- Holding Space no longer toggles pause repeatedly, arrow keys no longer scroll.
- Rotation is frame rate independent, so 120 Hz displays match 60 Hz speed.
- Reduced motion starts paused on a static frame.
- Reset view button and R key, pause state exposed with aria-pressed.
- Zero size resize events are ignored, and a fallback message shows if WebGL or the Three.js CDN fails.
