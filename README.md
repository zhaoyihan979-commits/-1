# Douyin Pocket Arcade

Three original, mobile-first HTML5 mini-game prototypes prepared for local adaptation with the Douyin Mini Game CLI.

## Games
1. **Pulse Courier** — tap when the moving signal enters the delivery window.
2. **Mirror Bloom** — rotate mirror tiles to connect the light source to the flower.
3. **Gravity Garden** — drag falling fruit into matching baskets.

## Run locally
Open `index.html` in a modern browser, or run `python -m http.server 4173` and visit `http://localhost:4173`.

No build step or third-party dependency is required. This browser source is **not** a signed Douyin package.

## Repository layout
- `index.html`, `styles.css`: game hub and responsive presentation.
- `games/<game>/`: standalone game source.
- `assets/`: original vector cover artwork.
- `docs/`: research, QA status and local handoff checklist.

## Status
Source handoff baseline v0.1.0. Real-device playtesting, 10+ rounds / 10+ minutes per game, FPS/memory profiling, audio, vibration and Douyin runtime compatibility remain pending. See [QA report](docs/test-report.md) and [local acceptance checklist](docs/acceptance-checklist.md).