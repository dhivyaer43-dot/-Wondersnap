 # WonderSnap ✋✨

A gesture-controlled interactive visual experience. Move your hand in front of the webcam and control 3D particle effects in real time.

**Live demo:** https://dhivyaer43-dot.github.io/Wondersnap/

## Features
- Real-time hand tracking with **MediaPipe Hand Landmarker** (21 landmarks)
- Gesture recognition: 🤏 pinch, ✋ open palm, ✊ fist
- 5,000 particles rendered with **Three.js / WebGL** that follow your hand
- Snapshot: press **S** (or click Snap) to save the visual as a PNG

## Gestures
| Gesture | Effect |
|---|---|
| Pinch | Particles gather into a tight cluster (pink) |
| Open palm | Particles explode outward (green) |
| Fist | Particles tighten (orange) |
| Move hand | Particles follow your hand |

## Tech stack
JavaScript, MediaPipe Tasks Vision, Three.js, WebGL, HTML/CSS

## How it works
```
Webcam -> MediaPipe (hand landmarks) -> Gesture logic -> Three.js (particles)
```

## Run locally
1. Download this repository
2. Open a terminal in the folder and run: `python -m http.server 8000`
3. Open `http://localhost:8000` in Chrome and allow camera access

## What I customized
- Rewrote gesture detection logic (pinch / open palm / fist)
- Customized colors, particle behaviour and gesture-to-effect mapping
- Added snapshot (PNG save) feature
- Built with the help of AI tools for debugging and understanding the codebase

## Privacy
All processing happens in your browser. No video is uploaded or stored.
