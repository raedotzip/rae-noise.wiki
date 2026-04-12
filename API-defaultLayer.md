# defaultLayer()

Returns a new noise layer configuration with sensible defaults.

The returned object omits `id` — the renderer assigns one automatically
when the layer is added via [RaeNoiseRenderer.addLayer](API-RaeNoiseRenderer.addLayer).

Default values:
| Property       | Default          |
|----------------|------------------|
| `plugin`       | `"noise"`        |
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
| `visible`      | `true`           |

**Returns** A default layer configuration without an `id`.

**Example**

```ts
import { createRenderer, defaultLayer } from "rae-noise";

const renderer = createRenderer(canvas);
const id = renderer.addLayer({ ...defaultLayer(), noiseType: "worley", scale: 5 });
```

## Signature

```ts
defaultLayer(): [Omit](API-Omit)
```

**Returns:** [Omit](API-Omit)

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/d780998f44f3ff37156a3e1dba5bc184944a1791/packages/core/src/renderer/defaults.ts#L59) · Generated from source. Changes to this page should be made in the repository, not the wiki._
