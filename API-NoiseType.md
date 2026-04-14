# NoiseType

Available noise generation algorithms.

Each algorithm produces a distinct visual character. Choose based on the
aesthetic you need:

| Type       | Character                                                        |
|------------|------------------------------------------------------------------|
| ``simplex``  | Smooth gradient noise with few directional artifacts              |
| ``perlin``   | Classic gradient noise, slightly more grid-aligned than simplex   |
| ``worley``   | Cellular / Voronoi patterns — organic cell-like shapes            |
| ``fbm``      | Fractal Brownian Motion — multiple octaves of simplex for detail  |
| ``curl``     | Divergence-free, fluid-like patterns from a curl vector field     |

**Example**

````ts
renderer.addLayer({ noiseType: "fbm", octaves: 6 });
````

**Type:** `"simplex"` | `"perlin"` | `"worley"` | `"fbm"` | `"curl"`

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L53) · Generated from source. Changes to this page should be made in the repository, not the wiki._
