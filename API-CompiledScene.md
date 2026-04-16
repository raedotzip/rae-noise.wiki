# CompiledScene

> **Interface** · API Reference

A fully compiled scene, ready to be handed to the ``rae-noise/runtime``
entry point.

Contains no plugin code, no shader builders, no validation — just the
final data and the ordered replay list. This is the design-time →
production-time handoff format.

**Example**

````ts
const scene: CompiledScene = renderer.compile();
const json = JSON.stringify(scene);
// Ship `json` to production — the runtime replays it without any
// plugin code, builder, or validator.
````

**See also:** [RaeNoiseRenderer.compile](API-RaeNoiseRenderer.compile) to produce a compiled scene.

> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `layers`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L505#L505)_

**Type:** [CompiledLayer](API-CompiledLayer)[]

Ordered list of [layers](#layers), bottom-to-top.

### `v`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L503#L503)_

**Type:** `number`

Runtime format version. Bump when the replay contract changes.

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L501) · Generated from source. Changes to this page should be made in the repository, not the wiki._
