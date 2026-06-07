# CLAUDE.md

Single-file WebGL2 fractal art page. Everything lives in `index.html` - no build, no deps, no package.json.

## Git workflow rule

**Commit directly to `main`.** No feature branches, no PRs. This is a solo art project; review overhead is not wanted here.

## Architecture (all inside index.html)

- **Engine registry**: `ENGINES = { uw, mandelbrot, koch }`. Each engine is a closure satisfying `{id, name, init, reset, step, render, onClick, cameraTarget, needsReseed, hud, buildControls?, tick?, ownsCamera?}`. New fractal = new entry, sidebar mode button, done.
- **CA engine (`uw`)**: 2x R16UI 4096x4096 ping-pong textures, generic B/S rule shader (bitmask uniforms, no recompile). Texel value = palette band 1-6, 0 = dead. Scissor optimization only when rule is monotone (`survive === 0x1FF`).
- **Mandelbrot**: formula text -> expression compiler -> GLSL splice + CPU evaluator twin (boundary target scouting). Program swap only on successful link.
- **Koch**: CPU polyline -> 2D canvas raster -> texture blit.
- **Crossfade**: `snapshotFade()` copies the live canvas to a 2D overlay and fades it; used by reseed and mode switch.

## Conventions

- Bitcorp dark tokens in CSS `:root` (from ~/bitcorp-erp design system); dark theme only
- Zero per-frame allocations in steady state
- Verify changes with the headless browse skill: copy to /tmp, `goto file:///tmp/...`, screenshot. Headless daemon sometimes loses WebGL context on cold start - reload once before judging.
