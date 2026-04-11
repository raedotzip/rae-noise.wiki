# Layer

Discriminated union of all layer configuration types.

**Example**

```ts
for (const layer of renderer.getLayers()) {
  if (layer.backend === "noise") {
    layer.scale; // typed
  }
}
```

**Type:** [NoiseLayerConfig](API-NoiseLayerConfig)
