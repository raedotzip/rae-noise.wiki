# CompiledScene

A fully compiled scene, ready to be handed to the `rae-noise/runtime`
entry point.

Contains no plugin code, no shader builders, no validation — just the
final data and the ordered replay list. This is the design-time →
production-time handoff format.

**Example**

```ts
const scene: CompiledScene = renderer.compile();
const json = JSON.stringify(scene);
// Ship `json` to production — the runtime replays it without any
// plugin code, builder, or validator.
```

**See also:** [RaeNoiseRenderer.compile](API-RaeNoiseRenderer.compile) to produce a compiled scene.

## Properties

### `layers`

**Type:** [CompiledLayer](API-CompiledLayer)[]

Ordered list of layers, bottom-to-top.

### `v`

**Type:** `number`

Runtime format version. Bump when the replay contract changes.

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/b5ed2b30072c756d1156d3c86af7437ddc056789/packages/core/src/types/index.d.ts#L501) · Generated from source. Changes to this page should be made in the repository, not the wiki._
