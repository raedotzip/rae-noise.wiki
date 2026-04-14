# Layer

Discriminated union of all layer configuration types.

The [plugin](API-plugin) field acts as the discriminant. When branching on
``layer.plugin``, TypeScript will automatically narrow the layer to the
corresponding config type.

**Remarks**

Currently this is just [NoiseLayerConfig](API-NoiseLayerConfig), but the union will expand
as new plugins are added (particles, lines, images, etc.). Code that
switches on ``layer.plugin`` will get exhaustiveness checking for free.

**Example**

````ts
for (const layer of renderer.getLayers()) {
  if (layer.plugin === "noise") {
    console.log(layer.scale); // ← typed as number
  }
}
````

**Type:** [NoiseLayerConfig](API-NoiseLayerConfig)

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L404) · Generated from source. Changes to this page should be made in the repository, not the wiki._
