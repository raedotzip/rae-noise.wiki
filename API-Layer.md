# Layer

Discriminated union of all layer configuration types.

The [plugin](API-plugin) field acts as the discriminant. When branching on
`layer.plugin`, TypeScript will automatically narrow the layer to the
corresponding config type.

**Example**

```ts
for (const layer of renderer.getLayers()) {
  if (layer.plugin === "noise") {
    console.log(layer.scale); // ← typed as number
  }
}
```

**Type:** [NoiseLayerConfig](API-NoiseLayerConfig)
