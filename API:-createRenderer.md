# createRenderer()

Creates a new [RaeNoiseRenderer](API:-RaeNoiseRenderer) bound to the given canvas element.

This is the main entry point for the library. It initializes a WebGL2 context,
sets up a fullscreen quad, and starts a `requestAnimationFrame` render loop.
The canvas is automatically resized to match its CSS dimensions at the
device's pixel ratio.

**Returns** A renderer instance ready to accept layers.

**Example**

```ts
import { createRenderer } from "rae-noise";

const canvas = document.querySelector<HTMLCanvasElement>("#noise")!;
const renderer = createRenderer(canvas);

renderer.addLayer({ noiseType: "fbm", scale: 4, speed: 0.2 });
renderer.addLayer({ noiseType: "worley", blendMode: "screen", opacity: 0.5 });

// Later, clean up:
renderer.destroy();
```

## Signature

```ts
createRenderer(canvas: [HTMLCanvasElement](API:-HTMLCanvasElement)): [NoiseRenderer](API:-NoiseRenderer)
```

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `canvas` | [HTMLCanvasElement](API:-HTMLCanvasElement) | The `<canvas>` element to render into. Must support WebGL2. |

**Returns:** [NoiseRenderer](API:-NoiseRenderer)
