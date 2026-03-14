# Cosmic Symphony

An interactive particle physics art visualization — click to birth stars, right-click to spawn black holes, and watch gravity pull everything together into a living cosmic simulation.

## Features

- Click anywhere to spawn glowing star particles with mass and velocity
- Right-click to create black holes that attract and consume nearby stars
- Particles merge when they collide, growing in mass and size
- Black holes form dynamically as particles accumulate mass
- Real-time stats display (particle count, FPS)
- Sprite caching for smooth 60fps rendering
- Minimalist dark UI with gradient title and mode indicators

## Tech Stack

- Vanilla HTML / CSS / JavaScript
- Canvas 2D API
- No dependencies — single self-contained HTML file

## How to Run

Just open `cosmic-symphony.html` in any modern browser. No build step or server needed.

```bash
open cosmic-symphony.html
# or
python3 -m http.server 8000  # then visit http://localhost:8000/cosmic-symphony.html
```

## Controls

| Action | Effect |
|---|---|
| Left click | Spawn a star particle |
| Right click | Spawn a black hole |
| Watch | Gravity and merging do the rest |
