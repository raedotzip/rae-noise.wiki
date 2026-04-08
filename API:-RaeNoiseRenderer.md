# RaeNoiseRenderer

Public interface for the rae-noise renderer. Manages a stack of [NoiseLayer](API:-NoiseLayer)s,
composites them in real time via WebGL2, and renders to the target canvas.

Obtain an instance via [createRenderer](API:-createRenderer).

**Example**

```ts
import { createRenderer, defaultLayer } from "rae-noise";

const renderer = createRenderer(document.querySelector("canvas")!);
renderer.addLayer({ ...defaultLayer(), noiseType: "fbm", scale: 4 });
```

## Properties

### `addLayer`

**Type:** `(layer: [Partial](API:-Partial)) => `string``

Adds a new noise layer to the top of the stack.

### `destroy`

**Type:** `() => `void``

Stops the render loop, releases the WebGL program and vertex array, and
disconnects the resize observer. Call this when the renderer is no longer needed.

### `getLayers`

**Type:** `() => [NoiseLayer](API:-NoiseLayer)[]`

Returns a shallow copy of the current layer stack, ordered bottom to top.

### `removeLayer`

**Type:** `(id: `string`) => `void``

Removes a layer by its id. If the id is not found, this is a no-op.

### `reorderLayers`

**Type:** `(ids: `string`[]) => `void``

Reorders layers to match the given id sequence. Ids not present in the
current stack are ignored. If the resulting order has fewer layers than
the current stack, the reorder is skipped entirely.

### `updateLayer`

**Type:** `(id: `string`, patch: [Partial](API:-Partial)) => `void``

Patches one or more properties on an existing layer. Structural changes
(noise type, blend mode, octaves, warp, animate) trigger an automatic
shader recompilation.

