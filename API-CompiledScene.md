# CompiledScene

A fully compiled scene, ready to be handed to the `rae-noise/runtime`
entry point. Contains no backend code, no shader builders, no validation —
just the final data and the ordered replay list.

## Properties

### `layers`

**Type:** [CompiledLayer](API-CompiledLayer)[]

Ordered list of layers, bottom-to-top.

### `v`

**Type:** `number`

Runtime format version. Bump when the replay contract changes.

