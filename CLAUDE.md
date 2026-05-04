# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

```bash
npx serve .
# → http://localhost:3000
```

No build step. No bundler. Open `index.html` directly or serve it.

## Architecture

Single-file game: all logic lives in `game.js`. `index.html` is just a canvas mount.

**Game loop** — `requestAnimationFrame` → `loop(ts)` → `update(dt)` + `draw()`. `dt` capped at 50 ms to avoid physics tunneling on tab blur.

**State machine** — global `state` var: `'playing' | 'dead' | 'gameover'`. `update()` branches on it early; `dead` still ticks asteroids and particles, `gameover` only ticks particles.

**Entity lifecycle** — all entities have a `dead` boolean. Each frame: update → mark dead → filter arrays. No entity manager; arrays are module-level globals (`ship`, `bullets`, `asteroids`, `particles`).

**Collision** — circle vs circle via `dist(a,b) = Math.hypot(Δx,Δy)`:
- bullet→asteroid: `dist < a.radius`
- ship→asteroid: `dist < ship.radius + a.radius * 0.82` (0.82 shrinks hitbox for fairness)
- ship has `invincible` timer (3 s post-spawn) that skips collision check

**Asteroid split** — `Asteroid.split()` returns 2 new asteroids at `size - 1`; size 1 returns `[]`. Sizes: 3=large, 2=medium, 1=small. Radii: 50/30/16 px. Points: 20/50/100.

**Wrapping** — `wrap(v, max) = ((v % max) + max) % max` applied to x/y of every moving entity each frame. Canvas is toroidal (800×600).

**Controls** — raw `keydown`/`keyup` into `keys` dict. `justPressed` dict fires once per key event via `pressed(code)` (resets on read). Arrow keys have `preventDefault`.
