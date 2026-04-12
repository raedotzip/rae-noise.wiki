# LayerEntry

Manifest envelope for a single layer in an exported config.

The envelope holds the shared compositor/scene-graph fields; the
plugin-specific payload lives inside the opaque [data](API-data) blob,
owned by the plugin's [Plugin.serialize](API-Plugin.serialize) / [Plugin.deserialize](API-Plugin.deserialize)
pair.

This shape lets the serializer stay plugin-agnostic: adding a new
plugin doesn't require any changes to config or serializer code.

**Example**

```ts
const entry: LayerEntry = {
  plugin: "noise",
  bv: 1,
  name: "background",
  opacity: 0.8,
  blendMode: "add",
  data: { noiseType: "fbm", scale: 4, ... },
};
```

**See also:**  - [RendererConfig](API-RendererConfig) for the top-level config envelope.
 - [Plugin.serialize](API-Plugin.serialize) for producing the `data` blob.


## Properties

### `blendMode`

**Type:** [BlendMode](API-BlendMode)

Compositor blend mode.

### `bv`

**Type:** `number`

Plugin schema version the `data` blob was written under.

### `data`

**Type:** `unknown`

Plugin-specific payload, opaque to the serializer.

### `id`

**Type:** `string`

Layer id at export time. Preserved so parent references in
[parent](API-parent) round-trip correctly. The renderer allocates fresh
ids on import and remaps parents via an old-id → new-id table.

### `name`

**Type:** `string`

Human-readable name for the layer UI.

### `opacity`

**Type:** `number`

Compositor opacity `[0, 1]`.

### `parent`

**Type:** `string` | `null`

Parent layer id for scene-graph transform inheritance.

### `plugin`

**Type:** [PluginType](API-PluginType)

Plugin type string. Used to look up the correct (de)serializer.

### `transform`

**Type:** [Transform2D](API-Transform2D)

Local 2D transform; omitted if identity.

### `visible`

**Type:** `boolean`

Whether this layer is rendered.

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/e96c3e498112a948bc864b6aa57a59cc1d235c35/packages/core/src/types/index.d.ts#L737) · Generated from source. Changes to this page should be made in the repository, not the wiki._
