# FlowType

Flow types that control how noise coordinates evolve over time when animation is enabled.

- `linear` — Translates the noise field along the [direction](API:-direction) vector.
- `radial` — Expands the noise field outward from the center over time.
- `spiral` — Rotates the noise field around the center at a constant angular rate.
- `vortex` — Distance-dependent rotation where inner regions spin faster than outer regions.
- `turbulent` — Linear translation combined with simplex-based domain jitter for chaotic motion.

**Type:** `"linear"` | `"radial"` | `"spiral"` | `"vortex"` | `"turbulent"`
