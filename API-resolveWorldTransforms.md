# resolveWorldTransforms()

> **Function** · API Reference

Walk a layer list and resolve each layer's world-space transform by
composing its local [Transform2D](API-Transform2D) with its parent chain.

Returns a map keyed by layer id. Every layer in the input is guaranteed
to have an entry in the output, even if it has no transform (identity is
used as the fallback).

**Returns** A map from layer id to resolved [WorldTransform](API-WorldTransform).

**Example**

````ts
const transforms = resolveWorldTransforms(layers);
for (const layer of layers) {
  const world = transforms.get(layer.id)!;
  plugin.render(layer, time, w, h, world);
}
````

## Signature

```ts
resolveWorldTransforms(layers: [NoiseLayerConfig](API-NoiseLayerConfig)[]): [Map](API-Map)
```

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `layers` | [NoiseLayerConfig](API-NoiseLayerConfig)[] | The ordered layer stack (bottom to top). |

**Returns:** [Map](API-Map)

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/renderer/sceneGraph.ts#L71) · Generated from source. Changes to this page should be made in the repository, not the wiki._
