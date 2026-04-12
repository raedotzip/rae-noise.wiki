# Plugin

Interface implemented by rendering plugins.

A plugin is a self-contained visual module that knows how to render one
type of visual (noise, particles, lines, etc.). The renderer orchestrates
plugins and composites their output; each plugin manages its own shaders,
geometry, and per-frame rendering logic.

**Remarks**

## Lifecycle

1. [init](API-init) — called once when the plugin is first registered
2. [render](API-render) — called every frame for each visible layer owned by this plugin
3. [needsRecompile](API-needsRecompile) — checked when a layer's config changes
4. [recompile](API-recompile) — called when structural changes require a shader rebuild
5. [removeLayer](API-removeLayer) — called when a layer is deleted
6. [destroy](API-destroy) — called when the renderer shuts down

## Creating a custom plugin

```ts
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
```

**See also:**  - [RaeNoiseRenderer.registerPlugin](API-RaeNoiseRenderer.registerPlugin) to register a custom plugin.
 - The built-in noise plugin at `src/plugin/noise/` for a complete example.


## Properties

### `schemaVersion`

**Type:** `number`

Schema version of this plugin's layer config. Bump when you rename,
remove, or change the semantics of a field — the deserializer uses
this to migrate older blobs to the current shape.

**Remarks**

Each plugin versions its schema independently of the renderer config
envelope version. This means you can evolve your plugin's data format
without bumping the top-level config version.

### `type`

**Type:** [PluginType](API-PluginType)

Unique plugin type string (e.g., `"noise"`, `"particles"`).
Must match the [LayerBase.plugin](API-LayerBase.plugin) discriminant on layers this plugin owns.

### `compile`

**Type:** unknown



### `deserialize`

**Type:** unknown



### `destroy`

**Type:** unknown



### `init`

**Type:** unknown



### `needsRecompile`

**Type:** unknown



### `recompile`

**Type:** unknown



### `removeLayer`

**Type:** unknown



### `render`

**Type:** unknown



### `serialize`

**Type:** unknown

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/d780998f44f3ff37156a3e1dba5bc184944a1791/packages/core/src/types/index.d.ts#L565) · Generated from source. Changes to this page should be made in the repository, not the wiki._
