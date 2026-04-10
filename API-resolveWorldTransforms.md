# resolveWorldTransforms()

Walks a layer list and resolves each layer's world-space transform by
composing its local [Transform2D](API-Transform2D) with its parent chain,
Unity-style. Returns a map keyed by layer id.

Layers without a transform resolve to identity. Layers whose parent
id can't be found are treated as parentless. Cycles are rejected by
[Renderer.setParent](API-Renderer.setParent) at mutation time, so this walker trusts
the graph is a forest.

The current implementation is intentionally simple 2D composition —
position is additive in normalized canvas space, rotation adds,
scale multiplies component-wise. It's fine for positioning layers
hierarchically but it is *not* a true affine matrix compose, so
rotating a parent does not orbit its children around the parent's
position. That's a fine first cut because the current backends
(noise) ignore transforms entirely; upgrade to matrix compose when
a backend actually needs orbit behavior.

## Signature

```ts
resolveWorldTransforms(layers: [NoiseLayerConfig](API-NoiseLayerConfig)[]): [Map](API-Map)
```

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `layers` | [NoiseLayerConfig](API-NoiseLayerConfig)[] |  |

**Returns:** [Map](API-Map)
