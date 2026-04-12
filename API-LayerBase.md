# LayerBase

Base properties shared by every layer regardless of plugin type.

Plugin-specific layer configs extend this interface and narrow the
[plugin](API-plugin) field to a string literal for discriminated-union narrowing.

**Example**

```ts
// Every layer has these fields, regardless of plugin:
const base: LayerBase = {
  id: "abc-123",
  name: "background",
  plugin: "noise",
  opacity: 0.8,
  blendMode: "add",
  visible: true,
};
```

**See also:** [NoiseLayerConfig](API-NoiseLayerConfig) for the noise plugin's extension.

## Properties

### `blendMode`

**Type:** [BlendMode](API-BlendMode)

How this layer composites onto the layers below it.

### `id`

**Type:** `string`

Unique identifier assigned by the renderer when a layer is added.

### `name`

**Type:** `string`

Human-readable display name shown in the layer UI.

### `opacity`

**Type:** `number`

Layer opacity for blending. `0` is fully transparent, `1` is fully opaque.

### `parent`

**Type:** `string` | `null`

Optional parent layer id. When set, this layer's [transform](API-transform) is
composed with the parent's world transform each frame, Unity-style.
A parentless layer is anchored directly to the canvas.

**See also:** [RaeNoiseRenderer.setParent](API-RaeNoiseRenderer.setParent)

### `plugin`

**Type:** [PluginType](API-PluginType)

Which rendering plugin handles this layer.

### `transform`

**Type:** [Transform2D](API-Transform2D)

Local 2D transform relative to the parent (or canvas). Optional because
full-canvas plugins like noise can ignore it; defaults to identity.

**See also:** [RaeNoiseRenderer.setTransform](API-RaeNoiseRenderer.setTransform)

### `visible`

**Type:** `boolean`

Whether this layer is rendered. Hidden layers consume no GPU time.

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/0c6c21ca6a091ac55d1b0b83b299fb04bb218fff/packages/core/src/types/index.d.ts#L241) · Generated from source. Changes to this page should be made in the repository, not the wiki._
