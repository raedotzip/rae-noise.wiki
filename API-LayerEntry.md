# LayerEntry

> **Interface** · API Reference

Manifest envelope for a single layer in an exported config.

The envelope holds the shared compositor/scene-graph fields; the
[plugin](#plugin)-specific payload lives inside the opaque [data](#data) blob,
owned by the [plugin](#plugin)'s [Plugin.serialize](API-Plugin.serialize) / [Plugin.deserialize](API-Plugin.deserialize)
pair.

This shape lets the serializer stay [plugin](#plugin)-agnostic: adding a new
[plugin](#plugin) doesn't require any changes to config or serializer code.

**Example**

````ts
const entry: LayerEntry = {
  plugin: "noise",
  bv: 1,
  name: "background",
  opacity: 0.8,
  blendMode: "add",
  data: { noiseType: "fbm", scale: 4, ... },
};
````

**See also:**  - [RendererConfig](API-RendererConfig) for the top-level config envelope.
 - [Plugin.serialize](API-Plugin.serialize) for producing the ``data`` blob.


> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `blendMode`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L753#L753)_

**Type:** [BlendMode](API-BlendMode)

Compositor blend mode.

### `bv`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L747#L747)_

**Type:** `number`

Plugin schema version the ``data`` blob was written under.

### `data`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L761#L761)_

**Type:** `unknown`

Plugin-specific payload, opaque to the serializer.

### `id`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L743#L743)_

**Type:** `string`

Layer id at export time. Preserved so [parent](#parent) references in
[parent](#parent) round-trip correctly. The renderer allocates fresh
ids on import and remaps parents via an old-id → new-id table.

### `name`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L749#L749)_

**Type:** `string`

Human-readable [name](#name) for the layer UI.

### `opacity`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L751#L751)_

**Type:** `number`

Compositor [opacity](#opacity) ``[0, 1]``.

### `parent`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L757#L757)_

**Type:** `string` | `null`

Parent layer id for scene-graph [transform](#transform) inheritance.

### `plugin`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L745#L745)_

**Type:** [PluginType](API-PluginType)

Plugin type string. Used to look up the correct (de)serializer.

### `transform`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L759#L759)_

**Type:** [Transform2D](API-Transform2D)

Local 2D [transform](#transform); omitted if identity.

### `visible`

_[Source](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L755#L755)_

**Type:** `boolean`

Whether this layer is rendered.

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L737) · Generated from source. Changes to this page should be made in the repository, not the wiki._
