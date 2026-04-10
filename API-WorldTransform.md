# WorldTransform

A resolved world-space transform passed to a backend's `render` method
after the scene graph has been walked for the current frame. Backends
that care about placement (sprites, particles) use this; backends that
fill the entire canvas (noise) can ignore it.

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

