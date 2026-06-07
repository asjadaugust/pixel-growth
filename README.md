# Pixel Growth

Growing fractals, pixel by pixel. A single-file WebGL2 art page: pick a fractal engine, watch it grow on an infinite canvas, and feed it your own equations.

![Ulam-Warburton lattice](docs/screenshots/ulam-warburton.png)

No build step, no dependencies. Open `index.html` in any WebGL2-capable browser and it grows.

```bash
# that's the whole install
open index.html        # macOS
xdg-open index.html    # Linux
```

## Engines

| Engine | What it does | Camera |
|---|---|---|
| **Cellular automaton** | Ulam-Warburton lattice by default; any Life-like B/S rule | Zooms out as the structure grows |
| **Mandelbrot** | Escape-time fractal with a programmable iteration formula | Zooms in toward the set boundary, forever |
| **Koch snowflake** | Classic snowflake refined depth by depth | Static fit, refinement is the motion |

## Custom equations

### Escape-time formulas (Mandelbrot mode)

Type any iteration formula `z -> f(z, c)` into the sidebar. It is compiled to GLSL on the fly and hot-swapped into the fragment shader:

| Formula | Result |
|---|---|
| `z^2 + c` | The Mandelbrot set |
| `z^3 + c` | Multibrot-3 |
| `abs(z)^2 + c` | Burning Ship |
| `z^2 + c/z` | Inverted hybrid |

Grammar: `z`, `c`, numbers, `+ - * / ^`, parentheses, and `abs`, `sin`, `cos`, `exp` (all complex-valued, `abs` is componentwise). Exponents are integers 1-8. Bad input shows an inline error and the last good shader keeps rendering.

The same expression is also compiled to a CPU evaluator that scouts the set's boundary by random sampling, so the auto-zoom always dives somewhere interesting - even for formulas nobody has named yet.

![Multibrot-3](docs/screenshots/multibrot.png)
![Burning Ship](docs/screenshots/burning-ship.png)

### CA rules (cellular automaton mode)

Standard B/S notation plus a neighborhood toggle:

| Rule | Neighborhood | Behavior |
|---|---|---|
| `B1/S012345678` | von Neumann | Ulam-Warburton (default) - immortal fractal bloom |
| `B3/S23` | Moore | Conway's Game of Life |
| `B1357/S1357` | Moore | Replicator |
| `B2/S` | Moore | Seeds |

Rules with death start from a random soup patch; pure-growth rules bloom from a single seed. One generic GPU shader handles every rule - changing rules updates two bitmask uniforms, no recompile.

![Game of Life](docs/screenshots/life.png)
![Koch snowflake](docs/screenshots/koch.png)

## Controls

- **Click the canvas**: plant seeds (CA), steer the zoom (Mandelbrot), refine immediately (Koch)
- **Speed slider**: generations/s, zoom rate, or steps/s depending on engine
- **Palettes**: Salmon, Ember, Mint, Ice - applied live
- **Pause / Reseed**: reseed crossfades the old structure out over the fresh one

## URL parameters

Everything is shareable as a link:

```
?mode=mandelbrot&formula=z%5E3%20%2B%20c&palette=ember&speed=30
?mode=uw&rule=B3/S23&nb=moore
?mode=koch&palette=ice
```

The address bar updates live as you tweak, so copy it any time.

## How it works

- **CA simulation** runs on the GPU: two 4096x4096 R16UI textures ping-pong through a rule shader; each texel stores its birth generation, which drives the palette banding. A scissor-test bounding box keeps pure-growth rules cheap.
- **Mandelbrot** renders at quarter resolution into an offscreen texture and upscales with NEAREST filtering - that is where the pixel-art look comes from. Iteration depth ramps as the zoom deepens, and the zoom loops via crossfade when it hits the float32 precision wall (~10^5).
- **Koch** generates its polyline on the CPU (3 x 4^depth segments), rasterizes through a 2D canvas, and blits.
- The sidebar design tokens follow a dark enterprise theme (8px radius, 200ms easing, `#3399ff` accent).

The pixel grid, dark background, and salmon palette are an homage to the 50x50 sparkle-bloom frames in `images/` that started this project.
