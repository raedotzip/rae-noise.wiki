# RaeNoiseRenderer

> **Interface** · API Reference

Public interface for the rae-noise renderer. Manages a stack of layers,
composites them in real time via WebGL2, and renders to the target canvas.

Obtain an instance via [createRenderer](API-createRenderer).

**Example**

````ts
import { createRenderer, defaultLayer } from "rae-noise";

const renderer = createRenderer(document.querySelector("canvas")!);
renderer.addLayer({ noiseType: "fbm", scale: 4 });
renderer.addLayer({ noiseType: "worley", blendMode: "screen", opacity: 0.5 });

// Clean up when done:
renderer.destroy();
````

**See also:**  - [createRenderer](API-createRenderer) to create an instance.
 - [defaultLayer](API-defaultLayer) for default layer configuration values.


> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `addLayer`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L840#L840)_

**Type:** `(layer: [Partial](API-Partial)) => `string``

Adds a new layer to the top of the stack.

**Example**

````ts
const id = renderer.addLayer({ noiseType: "fbm", scale: 4 });
````

### `compile`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L911#L911)_

**Type:** `() => [CompiledScene](API-CompiledScene)`

Compile the current layer stack to a [CompiledScene](API-CompiledScene) for
shipping to the minimal production runtime. Strips everything the
runtime doesn't need (builders, defaults, validation) and bakes
[compile](#compile)-time constants into shaders where possible.

**See also:** [CompiledScene](API-CompiledScene) for the output format.

### `destroy`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L872#L872)_

**Type:** `() => `void``

Stops the render loop, releases all GPU resources, and disconnects
the resize observer. Call this when the renderer is no longer needed.

### `exportConfig`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L889#L889)_

**Type:** `() => [RendererConfig](API-RendererConfig)`

Exports the current layer stack as a serializable JSON config.

**See also:** [importConfig](#importconfig) to restore a config.

### `getLayers`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L866#L866)_

**Type:** `() => [NoiseLayerConfig](API-NoiseLayerConfig)[]`

Returns a shallow copy of the current layer stack, ordered bottom to top.

### `importConfig`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L899#L899)_

**Type:** `(config: [RendererConfig](API-RendererConfig)) => `void``

Replaces the current layer stack with the layers from a config object.
Validates and migrates the config if needed.

**See also:** [exportConfig](#exportconfig) to produce a config.

### `onFps`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L962#L962)_

**Type:** `(fps: `number`) => `void``

Optional callback invoked roughly every 500 ms with the current
frames-per-second count. Useful for performance overlays.

**Example**

````ts
renderer.onFps = (fps) => {
  document.getElementById("fps")!.textContent = `${fps} FPS`;
};
````

### `registerPlugin`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L949#L949)_

**Type:** `(plugin: [Plugin](API-Plugin)) => `void``

Registers a custom rendering plugin. Built-in plugins (noise) are
registered automatically by [createRenderer](API-createRenderer).

**Example**

````ts
renderer.registerPlugin(new ParticlePlugin());
renderer.addLayer({ plugin: "particles", count: 1000 });
````

**See also:** [Plugin](API-Plugin) for the interface custom plugins must implement.

### `removeLayer`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L847#L847)_

**Type:** `(id: `string`) => `void``

Removes a layer by its id. If the id is not found, this is a no-op.

### `reorderLayers`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L880#L880)_

**Type:** `(ids: `string`[]) => `void``

Reorders layers to match the given id sequence. If the resulting order
has fewer layers than the current stack, the reorder is skipped.

### `setParent`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L922#L922)_

**Type:** `(id: `string`, parentId: `string` | `null`) => `void``

Reparents a layer in the scene graph. Passing ``null`` detaches the
layer so it resolves directly against the canvas. Throws if the
reparent would create a cycle.

### `setTransform`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L931#L931)_

**Type:** `(id: `string`, patch: [Partial](API-Partial)) => `void``

Patches a layer's local [Transform2D](API-Transform2D). Does not trigger a
shader recompile — transforms are per-frame state.

### `updateLayer`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L861#L861)_

**Type:** `(id: `string`, patch: [Partial](API-Partial)) => `void``

Patches one or more properties on an existing layer. Structural changes
trigger an automatic shader recompilation for that layer's plugin.

**Example**

````ts
renderer.updateLayer(id, { scale: 8, speed: 0.5 });
````

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L827) · Generated from source. Changes to this page should be made in the repository, not the wiki._
