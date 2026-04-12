# Transform2D

A 2D affine transform describing a layer's position, rotation, and scale
relative to its parent (or the canvas, if parentless).

Position is in normalized canvas coordinates `[0, 1]`, where `(0.5, 0.5)`
is the canvas center. Rotation is in radians. Scale is a per-axis
multiplier applied after position/rotation.

Transforms compose Unity-style: a child's world transform is its local
transform multiplied by its parent's world transform, so moving a parent
moves all its children.

**Example**

```ts
// Offset a layer to the top-left quadrant, scaled down 50%:
renderer.setTransform(layerId, {
  position: [0.25, 0.25],
  scale: [0.5, 0.5],
});
```

**See also:**  - [WorldTransform](API-WorldTransform) for the resolved world-space version.
 - [RaeNoiseRenderer.setTransform](API-RaeNoiseRenderer.setTransform) to update a layer's transform.
 - [RaeNoiseRenderer.setParent](API-RaeNoiseRenderer.setParent) to build transform hierarchies.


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

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/96b9983d3d8574dc5552b38e155f48208f6bc443/packages/core/src/types/index.d.ts#L182) · Generated from source. Changes to this page should be made in the repository, not the wiki._
