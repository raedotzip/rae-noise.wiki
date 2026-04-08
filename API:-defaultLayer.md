# defaultLayer()

Returns a new layer configuration object with sensible defaults.

The returned object omits `id` — the renderer assigns one automatically
when the layer is added via [RaeNoiseRenderer.addLayer](API:-RaeNoiseRenderer.addLayer).

Default values:
| Property       | Default          |
|----------------|------------------|
| `noiseType`    | `"simplex"`      |
| `scale`        | `3.0`            |
| `octaves`      | `4`              |
| `speed`        | `0.3`            |
| `direction`    | `[1, 0]`         |
| `flowType`     | `"linear"`       |
| `contrast`     | `1.0`            |
| `brightness`   | `0.0`            |
| `palette`      | black → white    |
| `opacity`      | `1.0`            |
| `blendMode`    | `"add"`          |
| `animate`      | `true`           |
| `warp`         | `0.0`            |
| `curlStrength` | `0.0`            |

**Returns** A default layer configuration without an `id`.

**Example**

```ts
import { createRenderer, defaultLayer } from "rae-noise";

const renderer = createRenderer(canvas);
// Add a default layer, then customize:
const id = renderer.addLayer({ ...defaultLayer(), noiseType: "worley", scale: 5 });
```

## Signature

```ts
defaultLayer(): [Omit](API:-Omit)
```

**Returns:** [Omit](API:-Omit)
