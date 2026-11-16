# FPS Base — make.fun

A playable three.js first-person shooter base, built as a starting point for the
make.fun competition (opens Monday 16/11/2026). **Nothing here is a competition
submission** — this is a generic, reusable FPS base: arena, movement, shooting,
targets and HUD. Competition rules, theme and submission format were not
published yet at build time, so none are assumed here.

## Play it

Open `index.html` directly in a browser, or serve the folder with any static
server (e.g. `python3 -m http.server`) and open `http://localhost:8000`.
No install, no build step, no paid assets.

Live demo: https://muse.ai/s/fps-base-axh6xaxwpxo2x0xnxc/5rkT-ExNDKpFrWEbyT8lLFANd2426EY1ouGhxcnOKgs

## Controls

- **WASD** — move (Shift to sprint)
- **Mouse** — look (pointer lock; if pointer lock is unavailable, drag to look)
- **Click** — shoot
- **Esc** — pause (Resume / Restart)
- Touch devices: on-screen stick to move, drag to aim, FIRE button to shoot.

## What's in the game

- 40×40 m procedural arena: perimeter walls with lit trim, 12 crates as cover,
  ground grid, fog, hemisphere + shadowed sun lighting. No external assets.
- 6 floating spherical targets at varied heights, gently bobbing. A hit scores
  a point, flashes a hitmarker, plays a hit sound, hides the target briefly and
  respawns it at a new random free position. Targets never run out.
- Shooting: raycast from the camera, with tracer, muzzle flash, recoil and
  synthesized WebAudio shot/hit sounds (no audio files).
- HUD: score, shots fired, hits, accuracy, elapsed time, FPS readout.
- Start screen with instructions; pause overlay on Esc with Resume/Restart.

## Verification hook

Open the game with `?selftest=1` — it runs an automated self-test after load
(turn to face a target, fire, move forward) and writes the results into the
`#selftest-result` element and into `document.title`.

## Tech

- Single self-contained `index.html` (1.2 MB). three.js is included as a local
  bundled build inlined in the file (MIT-licensed, free) — no CDN dependency at
  runtime, no other external assets.
- All visuals are procedural; all sounds are synthesized with WebAudio.
