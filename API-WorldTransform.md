# WorldTransform

> **Interface** · API Reference

A resolved world-space transform passed to a plugin's [Plugin.render](API-Plugin.render)
method after the scene graph has been walked for the current frame.

Plugins that care about placement (sprites, particles) use this to [position](#position)
their draw calls. Plugins that fill the entire canvas (noise) can safely
ignore it.

**Remarks**

World transforms are recomputed every frame by [resolveWorldTransforms](API-resolveWorldTransforms).
They are read-only snapshots — mutating them has no effect on the scene.

**See also:** [Transform2D](API-Transform2D) for the local (pre-composition) version.

> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `anchor`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L215#L215)_

**Type:** [`number`, `number`]

Anchor point used when resolving [rotation](#rotation)/[scale](#scale).

### `position`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L209#L209)_

**Type:** [`number`, `number`]

Final world-space [position](#position) in normalized canvas coordinates.

### `rotation`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L211#L211)_

**Type:** `number`

Final world-space [rotation](#rotation) in radians.

### `scale`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L213#L213)_

**Type:** [`number`, `number`]

Final world-space [scale](#scale) ``[sx, sy]``.

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L207) · Generated from source. Changes to this page should be made in the repository, not the wiki._
