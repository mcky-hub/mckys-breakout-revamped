# Mcky's Breakout Revamped

## Play Online

🎮 [Play Mcky's Breakout Revamped](https://mcky-hub.github.io/mckys-breakout-revamped/)

Play directly in your browser. No download or installation required!

**Version 1.01** · Smash bricks · Chain combos · Survive 10 levels

A single-file, zero-dependency canvas brick-breaker. The entire game — graphics, synthesized
music and sound effects, and saved stats — lives in one HTML file with no external assets,
fonts, CDNs, or build step.

## Play it

1. Download or clone this repo:
   ```powershell
   git clone https://github.com/mcky-hub/mckys-breakout-revamped.git
   ```
2. Open [`mckys-breakout-revamped.html`](mckys-breakout-revamped.html) directly in any modern
   browser (`file://` works — no server or install needed).
3. Press **PLAY** (or Space/Enter).

> Note: GitHub displays the HTML file as source code. To actually play, download it and open
> it locally in your browser.

📖 New here? Read the [player guide (PDF)](mckys-breakout-guide-v1.01.pdf) for the full
brick and power-up reference.

## How to play

Bounce the ball off your paddle into the brick wall. Each level ends once you've destroyed
its required number of bricks (you don't need to clear every brick). Clear **Level 10** to
win. You start with **3 lives** (hard cap 9) — let the ball past your paddle and you lose one.
Lose all lives and the run ends.

Levels are procedurally generated (seeded, so a run's layouts are reproducible), the wall
grows each level, new brick types are introduced as you climb, and the ball keeps getting
faster — plus a gradual in-level speed ramp that resets when you lose a life.

### Controls

| Action | Desktop | Touch |
|---|---|---|
| Move paddle | Mouse, ←/→, or A/D | Drag |
| Launch ball / fire lasers | Click or Space | Tap |
| Pause / resume | P or Esc | — |
| Restart (pause/end screens) | R | On-screen button |
| Mute | M or 🔊 button | 🔊 button |
| Light/dark theme | T or ☀️/🌙 button | ☀️/🌙 button |

## Scoring & combo

- Every brick hit raises your **Combo** by 1 (even non-lethal and Gold-immune hits).
- Destroying a brick scores `ceil(base points × Combo)`, with a 30% chance of a further +30% bonus.
- Combo **resets when the ball bounces off the paddle** (unless PERSISTENT is active), and
  also resets when you lose a life. It carries over between levels.

## Bricks

| Brick | Hits | Base points | Notes |
|---|---|---|---|
| Red / Blue / Green | 1 | 10 | The basic bricks (only types in Levels 1–2) |
| White | 2 | 30 | Cracks and darkens after the first hit — from Level 3 |
| Black | 3 | 50 | Tough, cracks as it takes damage — from Level 5 |
| Silver | 4 | 0 | Grants **+1 life** on destroy instead of points; rare (~2 per level from Level 6) |
| Gold | 1 | 100 | **Immune** to ball and lasers unless DESTROYER is active; never required to clear a level — from Level 7 |

## Power-ups

Any destroyed brick has a **10% chance** to drop a power-up capsule. Catch it with the paddle
before it falls. With the exception of 1UP (immediate), **all active effects are cleared when
you lose a life or finish a level**.

| Power-up | Effect | Duration / stacking |
|---|---|---|
| 1UP | +1 life (max 9) | Immediate |
| WIDE | Paddle 25% wider | Until life lost / level end; non-stackable |
| CATCH | Ball sticks to the paddle; tap/click to relaunch | Until relaunch |
| SLOW | Ball speed ×0.85 | Until life lost / level end; non-stackable |
| LASER | Twin cannons; tap/click to fire | Until life lost / level end |
| DESTROY | White/Black/Silver/Gold die in 1 hit | Until life lost / level end |
| BARRIER | One-time floor save | Consumed when it saves the ball |
| BIG BALL | Ball 25% larger | Until life lost / level end; non-stackable |
| PERSIST | Next 10 paddle hits don't reset Combo | 10 charges |
| MADNESS | Destroying hits grant extra Combo per stack | Stackable; current level only |

## Features

- **Fully synthesized audio** — chiptune music loop (tempo rises each level), SFX, and
  jingles via Web Audio. No audio files. Mute with `M`.
- **Dark / light themes** — dark is the default; toggle with `T` or the header button.
  Your choice is remembered.
- **Persistent stats** — high score, games played, wins, best level (stored in
  `localStorage`; recorded once per finished run).
- **Mobile-friendly** — responsive layout, touch drag/tap controls, and touch-specific
  on-screen hints.
- **Particles and juice** — brick bursts, floating score popups, ball trail, paddle squash,
  and a rainbow barrier effect.

## Files in this repo

| File | Description |
|---|---|
| [`mckys-breakout-revamped.html`](mckys-breakout-revamped.html) | The complete game (one self-contained file) |
| [`mckys-breakout-guide-v1.01.pdf`](mckys-breakout-guide-v1.01.pdf) | Player guide PDF: controls, bricks, power-ups, tips |
| [`PROJECT_NOTES.md`](PROJECT_NOTES.md) | Developer notes: architecture, balance tables, design decisions, limitations, testing history |

## Tech

No dependencies — browser APIs only: Canvas 2D, Web Audio, `localStorage`, Pointer/Touch/
Mouse/Keyboard events, and `requestAnimationFrame`. The logical playfield is 800×600,
DPR-aware (up to 2×), and scales to fit your screen.

## Known limitations

- No mid-run resume: closing or refreshing mid-game loses the run (stats record finished runs only).
- Music starts on the first click/keypress (browser autoplay policy); if Web Audio is
  unavailable, the game simply runs silently.
