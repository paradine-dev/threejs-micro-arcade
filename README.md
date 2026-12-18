# threejs-micro-arcade

Lightweight, zero-build 3D WebGL micro-arcade runner built with Three.js and procedural Web Audio API sound effects.

## Highlights
- Shared geometries and materials with zero per-frame allocations for stable 60 FPS on desktop and mobile
- Smooth lane-lerp movement with dynamic bank tilt and hover motion
- Procedural Web Audio API sound effects (zero external audio files)
- Adaptive difficulty ramp + `localStorage` best-score persistence
- Keyboard (`A/D`, Arrow keys) and mobile touch controls (`touch-action: none`)

## Run Locally
Serve `index.html` with any local static server (e.g., `npx serve .` or `python -m http.server 8000`) and open `http://localhost:8000`.

## License
MIT
