# NoiseType

Available noise generation algorithms.

- `simplex` — Simplex noise, a gradient noise with fewer directional artifacts than Perlin.
- `perlin` — Classic Perlin noise, a widely-used gradient noise function.
- `worley` — Worley (cellular) noise, produces organic cell-like patterns.
- `fbm` — Fractal Brownian Motion, layers multiple octaves of simplex noise for natural-looking detail.
- `curl` — Curl noise, derived from the curl of a potential field — produces divergence-free, fluid-like patterns.

**Type:** `"simplex"` | `"perlin"` | `"worley"` | `"fbm"` | `"curl"`
