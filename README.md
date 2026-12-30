# AR/VR Game Power

An immersive AR/VR gaming experience concept with playable web prototype: collect power cores, avoid hazards, level up and chase the high score — designed to extend to WebXR headsets and mobile AR.

## Overview
Game Power puts the player inside an energy arena. Power cores spawn around the play space; collecting them charges your suit, while hazards drain it. Each level increases speed and spawn rate.

## Features
- Playable browser prototype (`index.html`, canvas-based, no dependencies)
- Player movement, power-core collection, hazards, lives and score
- Level progression with increasing difficulty
- Power-ups: shield, magnet, double score
- WebXR-ready design: gaze/controller input mapping documented below
- High-score persistence with localStorage

## Tech Stack
- HTML5 Canvas + Vanilla JavaScript for the prototype
- WebXR Device API / Three.js for the headset version
- Unity (C#) path for standalone VR builds (Quest)

## Controls
- Mouse / touch: move the player orb
- Collect gold cores (+10), avoid red hazards (-1 life)
- In VR: point-and-teleport movement, trigger to collect

## Getting Started
```bash
git clone https://github.com/alhusseineldaw/ar-vr-game-power.git
cd ar-vr-game-power
python3 -m http.server 8000   # then open http://localhost:8000
```

## Roadmap
- WebXR immersive-vr session with Three.js scene
- Mobile AR mode (hit-test surface placement)
- Multiplayer arena and leaderboards
- Sound design and haptic feedback

## Author
Alhussein Eldaw — Rawabi Systems, Muscat, Oman
GitHub: https://github.com/alhusseineldaw
