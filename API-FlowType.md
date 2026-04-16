# FlowType

Flow types that control how noise coordinates evolve over time when
animation is enabled.

Flow types only take effect when [NoiseLayerConfig.animate](API-NoiseLayerConfig.animate) is ``true``.
Some flow types use the [NoiseLayerConfig.direction](API-NoiseLayerConfig.direction) vector (linear,
turbulent), while others derive motion from the center point (radial,
spiral, vortex).

| Type         | Motion                                                         |
|--------------|----------------------------------------------------------------|
| ``linear``     | Translates along the [NoiseLayerConfig.direction](API-NoiseLayerConfig.direction) vector |
| ``radial``     | Expands outward from the canvas center                         |
| ``spiral``     | Rotates around the center at constant angular rate             |
| ``vortex``     | Distance-dependent rotation — inner regions spin faster        |
| ``turbulent``  | Linear translation + simplex-based domain jitter               |

**Example**

````ts
renderer.addLayer({
  flowType: "spiral",
  animate: true,
  speed: 0.5,
});
````

**Type:** `"linear"` | `"radial"` | `"spiral"` | `"vortex"` | `"turbulent"`

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L102) · Generated from source. Changes to this page should be made in the repository, not the wiki._
