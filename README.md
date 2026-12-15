# Nebula *by hand*

A 3D field of 3,000 particles you control with your hand through the webcam. Built with three.js and MediaPipe Hands in a single HTML file, with no build step.

**Live:** https://j1nx-82.github.io/nebula-by-hand/

## Gestures

| Gesture | Effect |
|---|---|
| One hand | The sphere follows your palm, moving it spins the sphere, tilting it rolls the sphere |
| Pinch and hold | A charge ring fills; release to burst the particles across the screen, then they reform |
| Two hands | Spread apart to grow, bring together to shrink |
| Finger count (0–10) | Changes the colour |
| Index fingertip | Pushes particles aside and drags them along as it moves (the mouse does this when no hand is in view) |
| Point (index finger only) | Draw glowing trails in the air that drift and fade (click-and-drag does this when no hand is in view) |
| Fast sideways swipe, open palm | Wipe the drawing |
| ✌️ / 🤘 / 👍 / 🤙 / 🖐 | Morphs into a torus / galaxy / heart / DNA helix / sphere |

## Keys

| Key | Action |
|---|---|
| `C` | Webcam as background |
| `K` | Show or hide the hand skeleton |
| `W` | Wipe the drawing |
| `M` | Mute |
| `Space` | Burst |
| `0`–`9` | Colour |
| `S` `T` `G` `H` `D` | Shapes |

## Run locally

The camera needs `https` or `localhost`:

```
python -m http.server 8000
```

Then open http://localhost:8000. Your camera feed stays in your browser and is never uploaded.
