# NoiseLayerConfig

Configuration for a noise layer. Extends [LayerBase](API-LayerBase) with noise-specific
properties like noise algorithm, scale, flow type, palette, and warping.

The noise plugin is the built-in visual type. It renders a fullscreen quad
with a dynamically generated GLSL fragment shader that samples one of several
noise algorithms and maps the result through a color palette.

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

### `direction`

**Type:** [`number`, `number`]

Normalized 2D direction vector `[x, y]` for linear and turbulent flow types.
Controls the direction the noise pattern moves when animated.

### `flowType`

**Type:** [FlowType](API-FlowType)

The animation flow pattern applied when [animate](API-animate) is `true`.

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

### `opacity`

**Type:** `number`

Layer opacity for blending. `0` is fully transparent, `1` is fully opaque.

### `palette`

**Type:** [PaletteStop](API-PaletteStop)[]

Color palette used to map noise values to colors. The noise output `[0, 1]` is
interpolated across these stops in order. Minimum 2 stops, maximum 8.

### `parent`

**Type:** `string` | `null`

Optional parent layer id. When set, this layer's [transform](API-transform) is
composed with the parent's world transform each frame, Unity-style.
A parentless layer is anchored directly to the canvas.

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

### `transform`

**Type:** [Transform2D](API-Transform2D)

Local 2D transform relative to the parent (or canvas). Optional because
full-canvas plugins like noise can ignore it; defaults to identity.

### `visible`

**Type:** `boolean`

Whether this layer is rendered. Hidden layers consume no GPU time.

### `warp`

**Type:** `number`

Domain warp intensity. Displaces the noise sampling coordinates using a secondary
simplex noise field, creating organic distortion. `0` disables warping.

