# Transform2D

> **Interface** · API Reference

A 2D affine transform describing a layer's [position](#position), [rotation](#rotation), and [scale](#scale)
relative to its parent (or the canvas, if parentless).

Position is in normalized canvas coordinates ``[0, 1]``, where ``(0.5, 0.5)``
is the canvas center. Rotation is in radians. Scale is a per-axis
multiplier applied after [position](#position)/[rotation](#rotation).

Transforms compose Unity-style: a child's world transform is its local
transform multiplied by its parent's world transform, so moving a parent
moves all its children.

**Example**

````ts
// Offset a layer to the top-left quadrant, scaled down 50%:
renderer.setTransform(layerId, {
  position: [0.25, 0.25],
  scale: [0.5, 0.5],
});
````

**See also:**  - [WorldTransform](API-WorldTransform) for the resolved world-space version.
 - [RaeNoiseRenderer.setTransform](API-RaeNoiseRenderer.setTransform) to update a layer's transform.
 - [RaeNoiseRenderer.setParent](API-RaeNoiseRenderer.setParent) to build transform hierarchies.


> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `anchor`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L190#L190)_

**Type:** [`number`, `number`]

Rotation/[scale](#scale) pivot in normalized layer coordinates. Defaults to ``[0.5, 0.5]`` (center).

### `position`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L184#L184)_

**Type:** [`number`, `number`]

Position offset in normalized canvas coordinates (0..1).

### `rotation`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L186#L186)_

**Type:** `number`

Rotation in radians, applied around the layer's [anchor](#anchor).

### `scale`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L188#L188)_

**Type:** [`number`, `number`]

Scale factor ``[sx, sy]``. ``[1, 1]`` is identity.

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L182) · Generated from source. Changes to this page should be made in the repository, not the wiki._
