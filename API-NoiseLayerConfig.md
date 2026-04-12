# NoiseLayerConfig

Configuration for a noise layer. Extends [LayerBase](API-LayerBase) with noise-specific
properties like noise algorithm, scale, flow type, palette, and warping.

The noise plugin is the built-in visual type. It renders a fullscreen quad
with a dynamically generated GLSL fragment shader that samples one of several
noise algorithms and maps the result through a color palette.

**Remarks**

Properties are split into two categories by how they affect the GPU:

**Structural** (trigger shader recompilation when changed):
`noiseType`, `flowType`, `octaves`, `animate`, `warp` (zero ↔ nonzero),
`curlStrength` (zero ↔ nonzero)

**Uniform-only** (uploaded per-frame, no recompilation):
`scale`, `speed`, `direction`, `contrast`, `brightness`, `palette`,
`opacity`, `warp` (within nonzero range), `curlStrength` (within nonzero range)

**Example**

```ts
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
```

**See also:**  - [defaultLayer](API-defaultLayer) for the full set of default values.
 - [NoiseType](API-NoiseType) for available noise algorithms.
 - [FlowType](API-FlowType) for available animation flow patterns.


## Properties

### `animate`

**Type:** `boolean`

Whether this layer's noise coordinates evolve over time.

### `blendMode`

**Type:** [BlendMode](API-BlendMode)

How this layer composites onto the layers below it.

### `brightness`

**Type:** `number`

Brightness offset added after contrast is applied. `0` is neutral; positive
values brighten, negative values darken. Range: `-1` – `1`.

### `contrast`

**Type:** `number`

Contrast adjustment applied to the noise output. `1.0` is neutral; values above
`1.0` increase contrast, values below soften it. Range: `0.1` – `4`.

### `curlStrength`

**Type:** `number`

Curl flow strength. Advects the sampling point along a curl noise vector field,
producing fluid-like displacement. `0` disables curl flow.

**Remarks**

Enabling curl (changing from 0 to nonzero or vice versa) triggers
a shader recompilation because the curl GLSL chunk must be included/excluded.

### `direction`

**Type:** [`number`, `number`]

Normalized 2D direction vector `[x, y]` for linear and turbulent flow types.
Controls the direction the noise pattern moves when animated.

**Remarks**

Only meaningful for `"linear"` and `"turbulent"` flow types.

### `flowType`

**Type:** [FlowType](API-FlowType)

The animation flow pattern applied when [animate](API-animate) is `true`.

**See also:** [FlowType](API-FlowType) for descriptions of each flow pattern.

### `id`

**Type:** `string`

Unique identifier assigned by the renderer when a layer is added.

### `name`

**Type:** `string`

Human-readable display name shown in the layer UI.

### `noiseType`

**Type:** [NoiseType](API-NoiseType)

The noise algorithm used to generate this layer's pattern.

### `octaves`

**Type:** `number`

Number of octaves for fractal noise (`fbm` type only). Each octave adds
progressively finer detail at half the amplitude. Range: `1` – `8`.

**Remarks**

Only meaningful when [noiseType](API-noiseType) is `"fbm"`. Ignored otherwise.

### `opacity`

**Type:** `number`

Layer opacity for blending. `0` is fully transparent, `1` is fully opaque.

### `palette`

**Type:** [PaletteStop](API-PaletteStop)[]

Color palette used to map noise values to colors. The noise output `[0, 1]` is
interpolated across these stops in order. Minimum 2 stops, maximum 8.

**See also:** [PaletteStop](API-PaletteStop) for the color triplet format.

### `parent`

**Type:** `string` | `null`

Optional parent layer id. When set, this layer's [transform](API-transform) is
composed with the parent's world transform each frame, Unity-style.
A parentless layer is anchored directly to the canvas.

**See also:** [RaeNoiseRenderer.setParent](API-RaeNoiseRenderer.setParent)

### `plugin`

**Type:** `"noise"`

Discriminant — this layer is handled by the built-in noise plugin.

### `scale`

**Type:** `number`

Spatial frequency multiplier. Higher values produce finer, more detailed noise;
lower values produce broader, smoother patterns. Typical range: `0.1` – `12`.

### `speed`

**Type:** `number`

Animation speed multiplier. `0` freezes the layer; higher values animate faster.

**Remarks**

Only takes effect when [animate](API-animate) is `true`.

### `transform`

**Type:** [Transform2D](API-Transform2D)

Local 2D transform relative to the parent (or canvas). Optional because
full-canvas plugins like noise can ignore it; defaults to identity.

**See also:** [RaeNoiseRenderer.setTransform](API-RaeNoiseRenderer.setTransform)

### `visible`

**Type:** `boolean`

Whether this layer is rendered. Hidden layers consume no GPU time.

### `warp`

**Type:** `number`

Domain warp intensity. Displaces the noise sampling coordinates using a secondary
simplex noise field, creating organic distortion. `0` disables warping.

**Remarks**

Enabling warp (changing from 0 to nonzero or vice versa) triggers
a shader recompilation because the warp GLSL chunk must be included/excluded.

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/e96c3e498112a948bc864b6aa57a59cc1d235c35/packages/core/src/types/index.d.ts#L310) · Generated from source. Changes to this page should be made in the repository, not the wiki._
