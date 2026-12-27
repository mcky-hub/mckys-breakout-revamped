# Mcky's Breakout Revamped — Project Notes

> Single-file, zero-dependency canvas brick-breaker. **One file:** `mckys-breakout-revamped.html`
> (~1,570 lines, embedded `<style>` + `<script>`, no external assets, fonts, CDNs, or build step).
> Open it directly in any modern browser (`file://` works). **Version 1.01** — label shown at the bottom center of the page, below the footer/help section (`#versionTag`). Last verified against source at v5 (Light/Dark themes + contrast pass) + the mobile menu-overlay fit fix (§14, §18).

---

## 1. Project specifications

| Item | Value |
|---|---|
| Deliverable | One self-contained HTML file; no server, no build, no dependencies |
| Playfield | Logical 800×600 canvas, `aspect-ratio: 4/3`, DPR-aware (≤2×), CSS-scaled to viewport |
| Lives | Start 3, **hard cap 9** (`MAX_LIVES`), numeric HUD (`♥ n`) |
| Levels | 10, procedurally generated (seeded RNG), each with a custom required-destroy count |
| Win condition | Clear Level 10's required count → victory fanfare + stats record |
| Lose condition | Lives reach 0 → game-over sting + stats record |
| Persistence | `localStorage` only: aggregate stats + theme preference (separate keys, see §9) |
| Audio | 100% synthesized Web Audio (SFX + chiptune loop + jingles); no audio files |
| Themes | Dark (default, original appearance) / Light toggle, persisted |
| Version | **1.01** — `#versionTag` label centered below the footer/help section (also ships with `mckys-breakout-guide-v1.01.pdf`) |

## 2. Architecture

Single-page layout, all logic in one `<script>` (strict mode). Section map (approximate, by order in file):

```
<head> pre-paint theme script (~8 lines)  → applies saved theme before first paint
CSS (:root dark vars + [data-theme="light"] overrides + components)
HTML  header (title, theme/mute buttons) · HUD · effects chips · canvas wrap + overlay · stats line · footer
JS    constants → brick/power-up tables → LEVELS → canvas fit → audio engine (getAudioCtx, beep,
      music sequencer, sfx+jingles) → RNG → theme storage → stats storage → state → effects/speed →
      HUD/chips → level generation → combo/scoring → FX helpers → hitBrick → power-ups → ball/paddle →
      update loop (update/updateBall/updateLasers/updatePowerups/updateFx) → level flow →
      overlays → rendering (background/bricks/paddle/ball/lasers/powerups/fx/barrier/hints) →
      main rAF loop → input handlers → boot
```

**Core state (globals):**
- `state`: `menu | playing | levelComplete | gameOver | victory | paused` (`pausedFrom` remembers resume target)
- `score, lives, level, combo`, `runSeed` (per-run level-generation seed)
- `bricks[], requiredDestroy, destroyedCount`, `lasers[], powerups[], particles[], popups[], ballTrail[]`
- `paddle {cx,y,w,h,vx,squash}`, `ball {x,y,r,dx,dy,stuck,stuckOffset}`
- `eff` — active effects object from `freshEffects()`:
  `{ widen, slow, laser, destroyer, barrier, ballSize, catch, persistCharges, madnessStacks }`
- `completing/completerTimer` (0.85s level-complete beat), `levelElapsed` (speed-ramp clock), `timeNow`, `laserCooldown`
- Audio: `audioCtx, masterGain, musicGain, noiseBuffer, muted, musicPlaying/musicTimer/musicLevel`
- Theme: `currentTheme` (JS mirror read by canvas), `memTheme`
- Stats: `memStats`, `recordCounted` (once-per-run guard)

**Main loop:** `requestAnimationFrame(loop)` self-requeues; `dt` clamped to 0.05s; `update(dt)` only runs in `playing`; `levelComplete` auto-advances after 3.5s; render every frame regardless of state.

## 3. Bricks

Defined in `BRICK_TYPES` (`hp`, `points`, `fill`, `edge`):

| Type | HP | Base pts | Notes |
|---|---|---|---|
| Red / Blue / Green | 1 | 10 | distinct colors; only types on L1–L2 |
| White | 2 | 30 | darkens + cracks after 1 hit |
| Black | 3 | 50 | crack stages at 1 and 2 damage |
| Silver | 4 | 0 | grants **+1 life on destroy only**; darkens/cracks per hit; Destroyer one-hits it |
| Gold | 1 | 100 | **immune** to ball & lasers unless Destroyer active (sparks + still builds combo); pulsing shimmer + shine sweep; never required for level completion |

**Scoring (`hitBrick` → `awardForDestroy`):** every brick hit (ball or laser, lethal or not, incl. Gold-immune hits) increments combo **first**; destroying then awards `ceil(base × combo)`, with a 30% chance of `ceil(base × combo × 1.3)` + `BONUS +30%` popup. Silver awards no points (life instead; `MAX LIVES` popup at cap, still counts toward required destroys + drop roll).

**Destroyer override:** with `eff.destroyer`, White/Black/Silver/Gold have `hp` forced to 0 on hit (ball and laser both route through `hitBrick`).

## 4. Levels (10, procedural)

Seeded `mulberry32(runSeed + lv*9973)` weighted-bag generation. Same run seed ⇒ same layouts (per-run variety, reproducible within a run). `LEVELS` table is the single source of truth:

| Lv | Grid | Required | Speed × | Palette introduced |
|---|---|---|---|---|
| 1 | 8×4 | 18 | 1.00 | Red/Blue/Green |
| 2 | 9×5 | 27 | 1.05 | — |
| 3 | 9×6 | 30 | 1.10 | + White |
| 4 | 10×7 | 39 | 1.15 | — |
| 5 | 11×7 | 45 | 1.20 | + Black |
| 6 | 11×8 | 54 | 1.25 | + Silver (**weight 2 ≈ 2 bricks/level**) |
| 7 | 12×8 | 57 | 1.30 | + Gold (rare) |
| 8 | 12×9 | 69 | 1.38 | all; Gold 16% |
| 9 | 13×10 | 81 | 1.46 | all; Gold 19% |
| 10 | 13×11 | 93 | 1.55 | all; Gold 22% |

- **Completion:** level ends the moment `destroyedCount >= requiredDestroy` (0.85s beat, then overlay). Leftovers discarded; Gold never blocks progress.
- **Completable guarantee:** `required = min(required, nonGoldCount)`, with a guard loop converting Gold→Red if non-Gold bricks are insufficient. Verified: required is always ≥1 and ≤ non-Gold count across seeds.
- Silver weights (L6–L10) are 2/100 by design (~1.8–2.9 per level measured over 200 seeds). L1–L5 contain zero Silver.
- Geometry derives from grid size; L10 bottom ≈ y 374, well above the paddle (`H−38`).

## 5. Combo system

- Starts 0 on new game; **+1 per brick hit**; **+1 extra per Madness stack on destroying hits only** (applied before that brick scores).
- **Resets to 0 when the ball bounces off the paddle**, unless Persistent has charges (then -1 charge, combo kept). Also resets on life loss and new game. Persists across level transitions (deliberate: only paddle hits/death/new game reset it — see §12 audit note).
- HUD `#comboVal` pulses on change; orange ≥5, red glow ≥12. On-canvas `COMBO xN` text at ≥3.

## 6. Power-ups

10% drop chance on any brick destroy (`DROP_CHANCE`); capsule falls at 145px/s, caught on paddle overlap, expires at floor. Uniform draw from 10 types (`POWERUP_KEYS = Object.keys(POWERUPS)` — defined once, shared by drop roll):

| Key | Label | Effect | Stacking / lifetime |
|---|---|---|---|
| up | 1UP | +1 life (cap 9; `MAX LIVES!` at cap) | immediate |
| widen | WIDE | paddle width ×1.25 (center-anchored, clamped to walls) | non-stackable |
| catch | CATCH | ball sticks at paddle-relative offset; click/Space relaunches | ends on relaunch; combo reset applies on stick, not relaunch |
| slow | SLOW | ball speed ×0.85 | non-stackable |
| laser | LASER | twin bolts (150ms cooldown), 1 dmg/hit; Gold immune | until life lost / level end |
| destroyer | DESTROY | White/Black/Silver/Gold die in 1 hit (ball+laser) | until life lost / level end |
| barrier | BARRIER | one-time floor bounce (rainbow wavy line) | consumed on save |
| ballsize | BIG BALL | ball radius ×1.25 | non-stackable |
| persistent | PERSIST | next **10** paddle hits don't reset combo | charges; re-pickup ignored while active |
| madness | MADNESS | destroying hits grant +(1+stacks) combo | **stackable**; **per-level only** (v4: resets each level + on death) |

**Lifetime rule (v4):** *all* effects incl. Madness clear on life loss **and** on level transition (`clearEffects()` in `loadLevel`/`loseLife`). Non-stackable re-pickups show an "already active" popup and do nothing. Active chips in `#effectsBar` mirror state (Madness chip shows `xN`).

Lasers: `updateLasers` **sub-steps** (≤8px/step) so a bolt cannot tunnel a brick on a jank frame (verified 0 tunnels multi-frame at 60fps and 50ms clamp).

## 7. Ball speed model

`currentSpeed() = BASE_SPEED(345) × level.speed × speedRamp() × (slow ? 0.85 : 1)`

- **Ramp:** `1 + min(0.30, 0.05 × levelElapsed/60)` — +5%/minute within a level, capped +30% at 6 min. `levelElapsed` advances only inside `update()` (paused time excluded), resets on `loadLevel` **and on life loss** (death returns ball to level base speed — verified).
- `renormalizeBall()` runs on every brick hit (and slow pickup): re-normalizes to `currentSpeed()` **plus two anti-stall guards**:
  - min |dx| = 8% of speed (anti-vertical-loop),
  - min |dy| = 8% of speed (anti-horizontal-glide, added after bot playtest found a ~2° glide rally).
  Both preserve signs and total speed. Paddle bounce applies the same min-dx floor. Wall bounces do **not** renormalize (speed catches up at next brick/paddle contact — intentional, verified benign).
- Paddle bounce angle: hit offset → ±65° max; min vertical enforced implicitly by angle cap. Launch angle from stuck offset + clamped paddle velocity influence.
- Ball sub-stepping in `updateBall`: steps of ≤0.7·r (cap 24) — no tunneling at max speed (695px/s verified 60/60).

**Level-complete beat (by design):** during the 0.85s `completing` window the ball keeps flying and can still score; `levelComplete()` then clears effects. Stale velocity is discarded by `loadLevel` (ball re-stuck). Verified harmless.

## 8. Audio (Web Audio, all synthesized)

Single shared `AudioContext` (`getAudioCtx()`, lazily created/resumed inside gesture handlers), routed `masterGain(0.9) → destination`, music on separate `musicGain(0.16) → masterGain`. Mute (`setMuted`) zeroes master gain — affects SFX, jingles, and music together.

- **SFX (`beep(freq,dur,type,gain,when?)`):** hit (pitch rises with combo, capped), crack, gold, immune, bounce laser, power, lose. Stubborn try/catch — audio failure never breaks gameplay.
- **Chiptune sequencer:** lookahead scheduler (`setInterval` 25ms, schedules 0.12s ahead), 128-step loop (8 bars × 16 sixteenths):
  - Lead (square): original 128-note pentatonic-ish line (`LEAD_LINE`), Am–F–C–G progression.
  - Bass (triangle): roots `CHORD_ROOTS` [A2 F2 C3 G2 …], pulse + fifth decoration.
  - Drums: kick (sine drop) on quarters, snare (bandpassed noise) on 2&4, hats (highpassed noise, shared 1s `noiseBuffer`) on 16ths.
  - **Tempo:** `bpmForLevel = 140 + (lv−1)×3` (140→167). Scheduler reads tempo live, so level changes retune seamlessly. Double-start guarded (`musicPlaying` flag; exactly-one-interval verified).
- **Lifecycle:** starts in `newGame()`/`advanceAfterLevel()`; **stops** on pause (P/blur), level-complete, game-over, victory, and menu. Resume restarts via `resumeGame()`.
- **Jingles** (`sfx.levelClear/victory/gameOver`, `setTimeout`-staggered `beep`s): L1–9 clear arpeggio C5-E5-G5-C6(+hold); L10 fanfare + chord; game-over descending sting. Fired exactly once per transition (invocation-counted in tests); music stops first so they don't overlap.
- **Mute:** `M` key or header 🔊 button (blurs after click). Session-only (not persisted).

## 9. Persistence (localStorage)

Two independent keys, both with try/catch + in-memory fallback (`memStats`/`memTheme`) so private-mode/quota errors never break the game:

| Key | Contents | Written when |
|---|---|---|
| `mckysBreakoutStatsV1` | `{highScore, gamesPlayed, wins, bestLevel(1–10), lastPlayed}` | **exactly once per finished run** — game-over branch of `loseLife()` or L10 victory in `levelComplete()`, via `recordGameEnd()` + `recordCounted` guard (reset in `newGame()`). Refresh/abandon mid-game does **not** count. |
| `mckysBreakoutThemeV1` | `"light" \| "dark"` | on every explicit toggle (`setTheme`) |

- Loaders validate/coerce shape (corrupted JSON, wrong types, out-of-range → defaults; `bestLevel` clamped 1–10). Stats display (`#statsLine`, `textContent` only) shows aggregate: high score · games · wins · best level · last-played date. Overlays show `🏆 NEW HIGH SCORE!` when beaten (`isNewHigh` from `recordGameEnd`).
- Audio context note: headless testing showed context stays `suspended` without a real gesture — by design (autoplay policy); first click/keypress resumes it.

## 10. Themes (Light/Dark)

- **Dark is the default and pixel-stable:** `:root` holds the original palette; `[data-theme="light"]` on `<html>` overrides variables only. No duplicated stylesheets, no redesign.
- **Pre-paint:** tiny blocking script in `<head>` reads `mckysBreakoutThemeV1` and sets `data-theme` before first paint (no flash). Boot `setTheme(loadThemePref(), false)` syncs button glyph/`aria-pressed`/JS mirror without re-saving.
- **Toggle UI:** header pill left of mute (☀️ dark / 🌙 light, `aria-pressed`), class `.iconBtn` shared with mute; `T` key also toggles. Instant switch (no transition, deliberate).
- **Canvas:** `drawBackground()` branches on `currentTheme`: dark navy gradient (unchanged) vs pale blue-grey in light. Ball: bright white-blue in dark; deep navy (`#2563eb→#172554` + outline, darker trail) in light; Destroyer gold in both (with dark rim in light — see §13).
- **First-visit default is dark** (does not follow OS `prefers-color-scheme`, to preserve existing users' appearance). `color-scheme` property follows the theme for native UI.
- **Contrast pass (v5 follow-up):** Black bricks lightened in dark mode only (`#46586b` fill + `#8fa9bf` edge vs field 1.24→4.65); White/Silver/Gold bricks get slate/brown outlines in light mode; lasers get a dark-red backing in light mode; pale chips (Wide/Catch/Slow/Big Ball) use deep theme-aware text colors; white popups render slate in light mode; title gradient deepens in light via `--title-grad`.

## 11. Controls & input

| Input | Action |
|---|---|
| Mouse move | paddle follows (always) |
| Mouse click | move + launch/fire (desktop) |
| ←/→ or A/D | paddle (560px/s) |
| Touch drag | paddle follows finger |
| Touch tap | launch/fire **only** (does not move paddle — v4 fix; `touchstart` also resumes audio) |
| Space / Enter | launch/fire; start from menu; next-level; restart from end screens |
| P / Esc | pause/resume |
| R | restart from game-over/victory/paused |
| M | mute toggle |
| T | theme toggle |

**Guards (hard-won):** `e.repeat` ignored; overlay/mute/theme buttons `blur()` after click (prevents Space-on-focused-button double-activation — proven bug, fixed); `keys.clear()` on window blur (prevents stuck-key drift); blur auto-pauses. Overlay click-through only when clicking the overlay backdrop itself.

## 12. Game states & flow

```
menu ──PLAY──▶ playing ──required destroys──▶ (0.85s beat) ──▶ levelComplete ──▶ playing (next level)
  ▲               │  │                                                        │
  │               │  └── lives=0 ──▶ gameOver ──RESTART──▶ playing (L1)      ▼
  │               │                                          victory (after L10)
  │               └── P/Esc/blur ──▶ paused ──▶ playing
  └────────────────── showMenu() (boot)
```
Level-complete auto-advances after 3.5s if the button/keys aren't used. `primaryAction()` is the single entry for launch/fire/start/next/restart/resume — every input device funnels through it.

## 13. Rendering & FX

- Canvas 2D, DPR-transformed (`fitCanvas`), `roundRect` helper (avoids `ctx.roundRect` compat issues).
- `drawBrick`: per-type gradients; Gold pulse+shine sweep; Silver 4-stage darkening; White/Black crack overlays; damage text (`+1 LIFE`, `GOLD`).
- `drawBall`: radial gradient + glow shadow; **light-mode navy variant with outline**; Destroyer gold variant (dark rim in light mode); 12-frame trail.
- `drawBarrier`: wavy sine path (undulating `timeNow`-driven) stroked with full-width spectrum gradient (`RAINBOW` array) + white core pass; save burst spawns particles in all 6 hues.
- Particles (gravity 420px/s², rotation), floating popups (rise + fade, dark stroke under text), ball trail, paddle squash animation, twinkling starfield (seeded, static positions).
- Power-up capsules: pill shape, glow, slight rotation wobble, label text in per-type colors.

## 14. Mobile & responsive

- Viewport meta with `user-scalable=no`; canvas `touch-action:none`; body `overscroll-behavior:none`.
- `.wrap` width `min(800px, 100%, 120vh)` — height-capped so landscape phones fit without scrolling.
- `@media (max-width:560px)`: fluid stat tiles, smaller chips/text. `@media (max-height:500px) landscape`: compressed header, no footer. `@media (pointer:coarse)`: ≥44px tap targets.
- **Menu-overlay fit (mobile fix):** the menu overlay is absolutely positioned in the 4:3 canvas box, so on narrow phones its content (title + intro + legend + explainer + PLAY + controls) exceeded the box height and centered-flex overflow clipped both ends — PLAY sliced at the bottom, overlay title/controls gone (reported on a POCO X8 Pro Max; affects any narrow portrait viewport). Fix, desktop/fine-pointer untouched:
  - `#overlay` base: `justify-content:safe center` + `overflow-y:auto` + `touch-action:pan-y` — content can scroll inside the overlay as a fallback instead of clipping.
  - `@media (max-width:560px)` menu compaction: padding 24→12px, gap 12→7px, smaller overlay text/legend, overlay button padding capped (still `min-height:44px`); `.menuTitle` (duplicates the page `<h1>`) and `.menuExplainer` paragraph (duplicated in the footer) are hidden. Same compaction under `@media (max-height:500px) and (orientation:landscape) and (pointer:coarse)`.
  - Touch wording: `.ctlTouch` / `.ctlDesktop` spans in the menu controls line and the footer swap under `@media (pointer:coarse)` ("Drag to move · Tap to launch & fire" vs Mouse/Arrows/Space text). Default (desktop) shows `.ctlDesktop` only.
  - Above-canvas tightening at ≤560px (body/header/HUD spacing, subtitle letter-spacing, empty `#effectsBar` `min-height:0`) so the stats line + footer are visible without scrolling on typical phones.
  - Verified with emulated touch viewports (Playwright contexts, `hasTouch`/`isMobile`): at 320×568, 360×740, 412×915 and 740×360 landscape the overlay fits with `scrollHeight == clientHeight` (no internal scroll needed) and PLAY + menu controls measure fully inside `.wrap`; footer visible without scrolling at ≥360×740 (at 320×568 it sits just below the fold on a normally scrollable page); tapping PLAY still starts the game. Desktop 1280×900 regression-checked: title/explainer/desktop controls unchanged, no overlay scrollbar.
- HUD flex-wraps; title uses `clamp()`. Known quirk: headless Edge min window ≈500px makes 390px screenshots crop — layout was verified by DOM overflow measurement instead (zero offenders).

## 15. Dependencies

**None.** No libraries, fonts, images, or audio files. Browser APIs only: Canvas 2D, Web Audio, `localStorage`, Pointer/Touch/Mouse/Keyboard events, `requestAnimationFrame`, CSS custom properties.

## 16. Design decisions & rationale (condensed history)

1. **Level ends on required-count, not full clear** — Gold bricks can't be destroyed without a random Destroyer drop; requiring them would soft-lock runs. Required counts were later raised +50% (18…93) with larger late grids so required stays comfortably below the non-Gold count (verified completable across seeds).
2. **Combo = raw multiplier** (`base × combo`, combo incremented before scoring) — first brick scores ×1. Simpler and chain-friendly vs tiered multipliers.
3. **Effect lifetime = until life lost / level end** for timed effects; **Madness is per-level** (v4, user-requested change from cross-level persistence — the earlier persistence had a wipe-order bug where `levelComplete()` cleared stacks before `loadLevel()` could restore them; the fix at the time is now superseded by full per-level reset).
4. **Destroyer one-hits White/Black/Silver/Gold** (ball + laser) — evolved from Gold-only to a full "tough-brick breaker."
5. **Silver = 4 HP, ~2% spawn** — from freebie 1-hit fountain to rare, earned extra life.
6. **Speed ramp per-level (+5%/min, cap +30%), resets on death** — chosen over per-run (compounds brutally with the 1.55× L10 multiplier) and over per-life-punishing variants; death reset added after user query.
7. **Anti-stall/anti-glide floors (8%)** — bot playtests found degenerate vertical loops and near-horizontal glides; guards preserve heading/speed while guaranteeing progress.
8. **Laser sub-stepping, blur key-clearing, button blur-on-click, touch tap≠move** — all from adversarial testing (see §18), fixed minimally at the exact fault site.
9. **Stats record only finished runs** — prevents refresh-farming the games counter; theme in a separate key so preference changes can never corrupt stats.
10. **Dark-first theming** — dark values copied verbatim into `:root`; light is pure override. First-visit default dark (no OS-follow) to avoid changing existing players' appearance unasked.

## 17. Known limitations

- **No mid-run resume:** closing/refreshing mid-game loses the run (stats record only finished games by design). No save-scumming protection needed — score is client-side only.
- **Headless/no-gesture audio:** AudioContext requires a user gesture (browser policy); music starts on PLAY click/keypress. If Web Audio is unavailable, game runs silently.
- **Canvas context loss** (`webglcontextlost`-equivalent for 2D) has no recovery handler — a lost context freezes rendering until reload (rare).
- **`visibilitychange` not handled:** background play relies on rAF throttling + blur-pause + 0.05s dt clamp; a hidden-but-focused tab advances slowly.
- **HUD hearts cap display:** lives hard-capped at 9 numerically; `updateHUD` forces a layout read (`void offsetWidth`) per combo pulse for the CSS animation restart (measured negligible: 1,000 pulses ≈ 35ms).
- **Audio in headless tests** verified logically (scheduling/lifecycle), not audibly; mobile verified by viewport measurement + synthetic touch events, not a physical device.

## 18. Testing history (what was actually run)

All verification was executed headless in Microsoft Edge (Chromium) via injected harnesses driving the real page/functions; results summarized — re-running the scratchpad scripts reproduces each suite.

| Suite | Coverage | Result |
|---|---|---|
| v1 core | levels completable, scoring `ceil`+bonus, combo reset/Persistent(10), Silver life, Gold immunity, Catch/Barrier/Laser, completion→victory, game-over→restart | Pass |
| v2 | Destroyer one-hits (ball+laser), +50% required + grid fit, Madness arithmetic/persistence/death-clear, speed ramp ×1.05@60s/×1.30 cap, Slow stacking | Pass |
| v3 | Lives cap 9 + numeric HUD, Silver stats (200 seeds/level, means 1.8–2.9), music lifecycle (start/pause/stop/tempo, single interval), jingles fire-once, mute (key+button) | Pass (1 threshold artifact explained) |
| v4 | Madness per-level reset, rainbow barrier hues (6 distinct in save burst), stats record/shape/corruption/throwing-storage, synthetic touch (tap≠move), mobile screenshots + overflow measurement | Pass 33/33 |
| v5 themes | toggle (button+T), persistence across reload, pre-paint attribute, corrupted/throwing theme storage, stats isolation, dark computed-style stability | Pass 20/20 |
| Production audit | 4,000-op fuzz, 30× restart churn (bounded arrays), listener/timer accounting, tunneling sweeps (ball 60/60, laser 0 tunnels multi-frame), render cost (L10 gold-heavy ≈2.7ms/frame) | Pass after 4 fixes (Madness wipe order, laser sub-step, blur keys, anti-stall) |
| Bot playtests | 3× ~5-min autonomous runs via real dispatched inputs (mouse/touch/keys/button clicks), per-tick invariant checks | Final run: **0 violations**, 4 levels cleared; found+fixed focused-button Space double-start, Widen wall overflow, near-horizontal glide |
| Contrast audit | Staged scene (all bricks/damage, 10 power-ups, ball states, lasers, paddle, barrier, FX, chips) pixel + computed-style ratios both themes; light-ball fix pixel-verified | Pass after light-mode fixes (see §10) |
| Mobile menu fit | User report on POCO X8 Pro Max: PLAY clipped + controls invisible in portrait. Playwright emulated-touch measurement at 320×568 / 360×740 / 412×915 / 740×360 landscape (PLAY + controls inside `.wrap`, overlay fits without scrolling, coarse-pointer wording swap, footer visibility) + 1280×900 desktop regression; PLAY tap starts game | Pass |
| v1.01 release prep | `#versionTag` "Version 1.01" label centered below the footer/help section; text-only PDF player guide (`mckys-breakout-guide-v1.01.pdf`, Edge print-to-PDF from HTML, no screenshots) covering goal/controls/scoring/bricks/power-ups; files prepared in a GitHub repo (`mckys-breakout-revamped`) | Pass |

**False alarms worth remembering:** `dump-dom` starves rAF (game loop needs the compositor; synchronous stepping proved the sim correct); headless min window ≈500px crops 390px screenshots (measure DOM instead); center-pixel sampling misjudges gradient highlights (always confirm visually).

## 19. Maintenance notes

- **Change one place, not many:** brick balance lives in `BRICK_TYPES`; level balance in `LEVELS`; power-up effects in `collectPowerup` + `POWERUPS`; drop pool auto-includes new keys via `Object.keys`.
- **Preserve invariants when editing:** combo increments before scoring; `recordGameEnd` exactly once per run (`recordCounted`); theme only via `setTheme` (canvas mirrors `currentTheme`); new buttons must `blur()` after click; new keydown actions need `e.repeat` guard awareness.
- **Storage keys are versioned** (`...V1`) — bump suffix for breaking shape changes; loaders already sanitize.
- **Dark appearance is a regression baseline:** treat `:root` values as frozen; new colors go through variables with a light override.
- Audio graph: everything routes through `masterGain` (mute) — new sounds must connect there, music to `musicGain`.
