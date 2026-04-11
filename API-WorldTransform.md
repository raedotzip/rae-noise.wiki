# WorldTransform

A resolved world-space transform passed to a plugin's [Plugin.render](API-Plugin.render)
method after the scene graph has been walked for the current frame.

Plugins that care about placement (sprites, particles) use this to position
their draw calls. Plugins that fill the entire canvas (noise) can safely
ignore it.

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

