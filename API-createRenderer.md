# createRenderer()

> **Function** · API Reference

Creates a new renderer bound to the given canvas element.

This is the main entry point for the library. It initializes a WebGL2 context,
registers the built-in noise plugin, sets up FBO compositing, and starts a
``requestAnimationFrame`` render loop. The canvas is automatically resized to
match its CSS dimensions at the device's pixel ratio.

**Returns** A renderer instance ready to accept layers.

**Example**

````ts
import { createRenderer } from "rae-noise";

const canvas = document.querySelector<HTMLCanvasElement>("#noise")!;
const renderer = createRenderer(canvas);

renderer.addLayer({ noiseType: "fbm", scale: 4, speed: 0.2 });
renderer.addLayer({ noiseType: "worley", blendMode: "screen", opacity: 0.5 });

// Later, clean up:
renderer.destroy();
````

**Example**

````ts
const config = { version: 1, layers: [
  { plugin: "noise", noiseType: "fbm", scale: 4, speed: 0.2, ... }
]};
const renderer = createRenderer(canvas);
renderer.importConfig(config);
````

**See also:**  - [RaeNoiseRenderer](API-RaeNoiseRenderer) for the full public API.
 - [Plugin](API-Plugin) for creating custom rendering plugins.
 - [defaultLayer](API-defaultLayer) for default layer configuration values.


## Signature

```ts
createRenderer(canvas: [HTMLCanvasElement](API-HTMLCanvasElement)): [Renderer](API-Renderer)
```

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `canvas` | [HTMLCanvasElement](API-HTMLCanvasElement) | The ``<canvas>`` element to render into. Must support WebGL2. |

**Returns:** [Renderer](API-Renderer)

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/renderer/renderer.ts#L531) · Generated from source. Changes to this page should be made in the repository, not the wiki._
