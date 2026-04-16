# NoiseLayerConfig

> **Interface** · API Reference

Configuration for a noise layer. Extends [LayerBase](API-LayerBase) with noise-specific
properties like noise algorithm, [scale](#scale), flow type, [palette](#palette), and warping.

The noise [plugin](#plugin) is the built-in visual type. It renders a fullscreen quad
with a dynamically generated GLSL fragment shader that samples one of several
noise algorithms and maps the result through a color [palette](#palette).

**Remarks**

Properties are split into two categories by how they affect the GPU:

**Structural** (trigger shader recompilation when changed):
``noiseType``, ``flowType``, ``octaves``, ``animate``, ``warp`` (zero ↔ nonzero),
``curlStrength`` (zero ↔ nonzero)

**Uniform-only** (uploaded per-frame, no recompilation):
``scale``, ``speed``, ``direction``, ``contrast``, ``brightness``, ``palette``,
``opacity``, ``warp`` (within nonzero range), ``curlStrength`` (within nonzero range)

**Example**

````ts
renderer.addLayer({
  noiseType: "fbm",
  octaves: 6,
  scale: 4,
  speed: 0.2,
  flowType: "spiral",
  palette: [
    [0.0, 0.0, 0.2],
    [0.2, 0.5, 1.0],
    [1.0, 1.0, 1.0],
  ],
});
````

**See also:**  - [defaultLayer](API-defaultLayer) for the full set of default values.
 - [NoiseType](API-NoiseType) for available noise algorithms.
 - [FlowType](API-FlowType) for available animation flow patterns.


> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `animate`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L364#L364)_

**Type:** `boolean`

Whether this layer's noise coordinates evolve over time.

### `blendMode`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L251#L251)_

**Type:** [BlendMode](API-BlendMode)

How this layer composites onto the layers below it.

### `brightness`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L355#L355)_

**Type:** `number`

Brightness offset added after [contrast](#contrast) is applied. ``0`` is neutral; positive
values brighten, negative values darken. Range: ``-1`` – ``1``.

### `contrast`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L350#L350)_

**Type:** `number`

Contrast adjustment applied to the noise output. ``1.0`` is neutral; values above
``1.0`` increase [contrast](#contrast), values below soften it. Range: ``0.1`` – ``4``.

### `curlStrength`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L380#L380)_

**Type:** `number`

Curl flow strength. Advects the sampling point along a curl noise vector field,
producing fluid-like displacement. ``0`` disables curl flow.

**Remarks**

Enabling curl (changing from 0 to nonzero or vice versa) triggers
a shader recompilation because the curl GLSL chunk must be included/excluded.

### `direction`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L339#L339)_

**Type:** [`number`, `number`]

Normalized 2D [direction](#direction) vector ``[x, y]`` for linear and turbulent flow types.
Controls the [direction](#direction) the noise pattern moves when animated.

**Remarks**

Only meaningful for ``"linear"`` and ``"turbulent"`` flow types.

### `flowType`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L345#L345)_

**Type:** [FlowType](API-FlowType)

The animation flow pattern applied when [animate](#animate) is ``true``.

**See also:** [FlowType](API-FlowType) for descriptions of each flow pattern.

### `id`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L243#L243)_

**Type:** `string`

Unique identifier assigned by the renderer when a layer is added.

### `name`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L245#L245)_

**Type:** `string`

Human-readable display [name](#name) shown in the layer UI.

### `noiseType`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L314#L314)_

**Type:** [NoiseType](API-NoiseType)

The noise algorithm used to generate this layer's pattern.

### `octaves`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L326#L326)_

**Type:** `number`

Number of [octaves](#octaves) for fractal noise (``fbm`` type only). Each octave adds
progressively finer detail at half the amplitude. Range: ``1`` – ``8``.

**Remarks**

Only meaningful when [noiseType](#noisetype) is ``"fbm"``. Ignored otherwise.

### `opacity`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L249#L249)_

**Type:** `number`

Layer [opacity](#opacity) for blending. ``0`` is fully transparent, ``1`` is fully opaque.

### `palette`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L362#L362)_

**Type:** [PaletteStop](API-PaletteStop)[]

Color [palette](#palette) used to map noise values to colors. The noise output ``[0, 1]`` is
interpolated across these stops in order. Minimum 2 stops, maximum 8.

**See also:** [PaletteStop](API-PaletteStop) for the color triplet format.

### `parent`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L261#L261)_

**Type:** `string` | `null`

Optional [parent](#parent) layer id. When set, this layer's [transform](#transform) is
composed with the [parent](#parent)'s world [transform](#transform) each frame, Unity-style.
A parentless layer is anchored directly to the canvas.

**See also:** [RaeNoiseRenderer.setParent](API-RaeNoiseRenderer.setParent)

### `plugin`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L312#L312)_

**Type:** `"noise"`

Discriminant — this layer is handled by the built-in noise [plugin](#plugin).

### `scale`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L319#L319)_

**Type:** `number`

Spatial frequency multiplier. Higher values produce finer, more detailed noise;
lower values produce broader, smoother patterns. Typical range: ``0.1`` – ``12``.

### `speed`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L332#L332)_

**Type:** `number`

Animation [speed](#speed) multiplier. ``0`` freezes the layer; higher values [animate](#animate) faster.

**Remarks**

Only takes effect when [animate](#animate) is ``true``.

### `transform`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L268#L268)_

**Type:** [Transform2D](API-Transform2D)

Local 2D [transform](#transform) relative to the [parent](#parent) (or canvas). Optional because
full-canvas plugins like noise can ignore it; defaults to identity.

**See also:** [RaeNoiseRenderer.setTransform](API-RaeNoiseRenderer.setTransform)

### `visible`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L253#L253)_

**Type:** `boolean`

Whether this layer is rendered. Hidden layers consume no GPU time.

### `warp`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L372#L372)_

**Type:** `number`

Domain [warp](#warp) intensity. Displaces the noise sampling coordinates using a secondary
simplex noise field, creating organic distortion. ``0`` disables warping.

**Remarks**

Enabling [warp](#warp) (changing from 0 to nonzero or vice versa) triggers
a shader recompilation because the [warp](#warp) GLSL chunk must be included/excluded.

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L310) · Generated from source. Changes to this page should be made in the repository, not the wiki._
