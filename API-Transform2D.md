# Transform2D

A 2D affine transform describing a layer's position, rotation, and scale
relative to its parent (or the canvas, if parentless).

Position is in normalized canvas coordinates `[0, 1]`, where `(0.5, 0.5)`
is the canvas center. Rotation is in radians. Scale is a uniform or
per-axis multiplier applied after position/rotation.

Transforms compose Unity-style: a child's world transform is its local
transform multiplied by its parent's world transform, so moving a parent
moves all its children.

## Properties

### `anchor`

**Type:** [`number`, `number`]

Rotation/scale pivot in normalized layer coordinates. Defaults to `[0.5, 0.5]` (center).

### `position`

**Type:** [`number`, `number`]

Position offset in normalized canvas coordinates (0..1).

### `rotation`

**Type:** `number`

Rotation in radians, applied around the layer's anchor.

### `scale`

**Type:** [`number`, `number`]

Scale factor `[sx, sy]`. `[1, 1]` is identity.

