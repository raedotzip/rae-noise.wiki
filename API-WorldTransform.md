# WorldTransform

A resolved world-space transform passed to a plugin's [Plugin.render](API-Plugin.render)
method after the scene graph has been walked for the current frame.

Plugins that care about placement (sprites, particles) use this to position
their draw calls. Plugins that fill the entire canvas (noise) can safely
ignore it.

**Remarks**

World transforms are recomputed every frame by [resolveWorldTransforms](API-resolveWorldTransforms).
They are read-only snapshots — mutating them has no effect on the scene.

**See also:** [Transform2D](API-Transform2D) for the local (pre-composition) version.

## Properties

### `anchor`

**Type:** [`number`, `number`]

Anchor point used when resolving rotation/scale.

### `position`

**Type:** [`number`, `number`]

Final world-space position in normalized canvas coordinates.

### `rotation`

**Type:** `number`

Final world-space rotation in radians.

### `scale`

**Type:** [`number`, `number`]

Final world-space scale `[sx, sy]`.

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/d780998f44f3ff37156a3e1dba5bc184944a1791/packages/core/src/types/index.d.ts#L207) · Generated from source. Changes to this page should be made in the repository, not the wiki._
