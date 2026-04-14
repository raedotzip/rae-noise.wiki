# LayerBase

> **Interface** · API Reference

Base properties shared by every layer regardless of [plugin](#plugin) type.

Plugin-specific layer configs extend this interface and narrow the
[plugin](#plugin) field to a string literal for discriminated-union narrowing.

**Example**

````ts
// Every layer has these fields, regardless of plugin:
const base: LayerBase = {
  id: "abc-123",
  name: "background",
  plugin: "noise",
  opacity: 0.8,
  blendMode: "add",
  visible: true,
};
````

**See also:** [NoiseLayerConfig](API-NoiseLayerConfig) for the noise [plugin](#plugin)'s extension.

> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `blendMode`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L251#L251)_

**Type:** [BlendMode](API-BlendMode)

How this layer composites onto the layers below it.

### `id`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L243#L243)_

**Type:** `string`

Unique identifier assigned by the renderer when a layer is added.

### `name`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L245#L245)_

**Type:** `string`

Human-readable display [name](#name) shown in the layer UI.

### `opacity`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L249#L249)_

**Type:** `number`

Layer [opacity](#opacity) for blending. ``0`` is fully transparent, ``1`` is fully opaque.

### `parent`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L261#L261)_

**Type:** `string` | `null`

Optional [parent](#parent) layer id. When set, this layer's [transform](#transform) is
composed with the [parent](#parent)'s world [transform](#transform) each frame, Unity-style.
A parentless layer is anchored directly to the canvas.

**See also:** [RaeNoiseRenderer.setParent](API-RaeNoiseRenderer.setParent)

### `plugin`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L247#L247)_

**Type:** [PluginType](API-PluginType)

Which rendering [plugin](#plugin) handles this layer.

### `transform`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L268#L268)_

**Type:** [Transform2D](API-Transform2D)

Local 2D [transform](#transform) relative to the [parent](#parent) (or canvas). Optional because
full-canvas plugins like noise can ignore it; defaults to identity.

**See also:** [RaeNoiseRenderer.setTransform](API-RaeNoiseRenderer.setTransform)

### `visible`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L253#L253)_

**Type:** `boolean`

Whether this layer is rendered. Hidden layers consume no GPU time.

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L241) · Generated from source. Changes to this page should be made in the repository, not the wiki._
