# Plugin

> **Interface** · API Reference

Interface implemented by rendering plugins.

A plugin is a self-contained visual module that knows how to [render](#render) one
[type](#type) of visual (noise, particles, lines, etc.). The renderer orchestrates
plugins and composites their output; each plugin manages its own shaders,
geometry, and per-frame rendering logic.

**Remarks**

## Lifecycle

1. [init](#init) — called once when the plugin is first registered
2. [render](#render) — called every frame for each visible layer owned by this plugin
3. [needsRecompile](#needsrecompile) — checked when a layer's config changes
4. [recompile](#recompile) — called when structural changes require a shader rebuild
5. [removeLayer](#removelayer) — called when a layer is deleted
6. [destroy](#destroy) — called when the renderer shuts down

## Creating a custom plugin

````ts
import type { Plugin, LayerBase } from "rae-noise";

interface ParticleLayerConfig extends LayerBase {
  plugin: "particles";
  count: number;
  size: number;
}

class ParticlePlugin implements Plugin<ParticleLayerConfig> {
  readonly type = "particles";
  readonly schemaVersion = 1;

  init(gl: WebGL2RenderingContext) { ... }
  render(layer, time, w, h, worldTransform) { ... }
  needsRecompile(prev, next) { return prev.count !== next.count; }
  recompile(id, layer) { ... }
  removeLayer(id) { ... }
  destroy() { ... }
  serialize(layer) { return { count: layer.count, size: layer.size }; }
  deserialize(data, version) { ... }
  compile(layer) { ... }
}

// Register with the renderer:
renderer.registerPlugin(myParticlePlugin);
renderer.addLayer({ plugin: "particles", count: 1000, size: 2 });
````

**See also:**  - [RaeNoiseRenderer.registerPlugin](API-RaeNoiseRenderer.registerPlugin) to register a custom plugin.
 - The built-in noise plugin at ``src/plugin/noise/`` for a complete example.


> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `schemaVersion`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L582#L582)_

**Type:** `number`

Schema version of this plugin's layer config. Bump when you rename,
remove, or change the semantics of a field — the deserializer uses
this to migrate older blobs to the current shape.

**Remarks**

Each plugin versions its schema independently of the renderer config
envelope version. This means you can evolve your plugin's data format
without bumping the top-level config version.

### `type`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L570#L570)_

**Type:** [PluginType](API-PluginType)

Unique plugin [type](#type) string (e.g., ``"noise"``, ``"particles"``).
Must match the [LayerBase.plugin](API-LayerBase.plugin) discriminant on layers this plugin owns.

### `compile`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L706#L706)_

```ts
compile(layer: [L](API-L)): [CompiledLayer](API-CompiledLayer)
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `layer` | [L](API-L) | The full layer config to [compile](#compile). |

Compile a layer config to a [CompiledLayer](API-CompiledLayer) the minimal runtime
can replay. This is the design-time → production-time transition:
shader source is finalized, [compile](#compile)-time constants are inlined,
unused code paths are dead-code eliminated.

**Remarks**

Called by the top-level compiler, not by the live renderer. The
compiled output should be self-contained — the runtime does not
have access to the plugin's builder, chunks, or schema.

**Returns** A compiled layer ready for the production runtime.

**See also:**  - [CompiledLayer](API-CompiledLayer) for the output format.
 - [RaeNoiseRenderer.compile](API-RaeNoiseRenderer.compile) for the top-level entry point.


### `deserialize`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L685#L685)_

```ts
deserialize(data: `unknown`, version: `number`): [Omit](API-Omit)
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `data` | `unknown` | The opaque blob from [serialize](#serialize). |
| `version` | `number` | The schema version the blob was written under. |

Inverse of [serialize](#serialize). Takes a raw ``data`` blob and the
``schemaVersion`` it was written under, and returns the plugin-specific
fields matching the current in-memory shape.

**Remarks**

Run migrations here. Add ``if (version < N)`` blocks for each schema
bump to rewrite the blob in place before extracting fields.

The caller supplies the shared [LayerBase](API-LayerBase) fields separately;
``deserialize`` only needs to reconstruct the plugin-specific parts.

**Returns** Plugin-specific fields (everything except [LayerBase](API-LayerBase) fields).

**See also:** [serialize](#serialize) for the forward operation.

### `destroy`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L647#L647)_

```ts
destroy(): `void`
```

Release all GPU resources owned by this plugin (programs, buffers,
textures, VAOs). Called when the renderer is destroyed.

### `init`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L590#L590)_

```ts
init(gl: [WebGL2RenderingContext](API-WebGL2RenderingContext)): `void`
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `gl` | [WebGL2RenderingContext](API-WebGL2RenderingContext) | The WebGL2 rendering context shared by all plugins. |

Called once when the plugin is first registered with the renderer.
Create WebGL programs, buffers, textures, and other GPU resources here.

### `needsRecompile`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L624#L624)_

```ts
needsRecompile(prev: [L](API-L), next: [L](API-L)): `boolean`
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `prev` | [L](API-L) | The layer config before the update. |
| `next` | [L](API-L) | The layer config after the update. |

Called when a layer's config changes. Return ``true`` if the plugin
needs to [recompile](#recompile) its shader / rebuild resources for this layer.

**Remarks**

Only check structural fields that affect the shader. Uniform-only
changes (speed, opacity, palette values) should return ``false`` —
they are uploaded per-frame without recompilation.

**Returns** ``true`` if [recompile](#recompile) should be called.

### `recompile`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L633#L633)_

```ts
recompile(layerId: `string`, layer: [L](API-L)): `void`
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `layerId` | `string` | The unique id of the layer being recompiled. |
| `layer` | [L](API-L) | The updated layer configuration. |

Called when a structural layer config change requires a shader rebuild.
Only called after [needsRecompile](#needsrecompile) returns ``true``.

### `removeLayer`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L641#L641)_

```ts
removeLayer(layerId: `string`): `void`
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `layerId` | `string` | The unique id of the removed layer. |

Called when a layer is removed. Clean up any per-layer GPU resources
(programs, textures, buffers) associated with this layer id.

### `render`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L603#L603)_

```ts
render(layer: [L](API-L), time: `number`, width: `number`, height: `number`, worldTransform: [WorldTransform](API-WorldTransform)): `void`
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `layer` | [L](API-L) | The layer configuration with all current values. |
| `time` | `number` | Elapsed time in seconds since the renderer started. |
| `width` | `number` | Render target width in physical pixels. |
| `height` | `number` | Render target height in physical pixels. |
| `worldTransform` | [WorldTransform](API-WorldTransform) | Resolved world-space transform from the scene graph walk.                         Full-canvas plugins (noise) may ignore this. |

Render a single layer to the currently bound framebuffer.
The compositor binds the layer's FBO before calling this.

### `serialize`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L665#L665)_

```ts
serialize(layer: [L](API-L)): `unknown`
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `layer` | [L](API-L) | The full layer config including shared fields. |

Convert an in-memory layer config to the opaque ``data`` blob stored in
a [LayerEntry](API-LayerEntry). Strip the shared fields ([LayerBase](API-LayerBase)) —
the envelope stores those separately.

**Remarks**

Return a plain JSON-safe object. Avoid ``Float32Array``, ``Map``, or other
non-serializable types — the data must survive ``JSON.stringify``.

**Returns** An opaque, JSON-safe blob containing only plugin-specific data.

**See also:** [deserialize](#deserialize) for the inverse operation.

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L565) · Generated from source. Changes to this page should be made in the repository, not the wiki._
