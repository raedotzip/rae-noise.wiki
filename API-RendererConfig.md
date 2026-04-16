# RendererConfig

> **Interface** · API Reference

Serializable renderer configuration. Represents the complete state
of all [layers](#layers), suitable for JSON export/import.

**Remarks**

Reserved top-level keys (``scene``, ``timeline``, ``assets``, ``post``, ``bindings``)
are not implemented yet, but are reserved so future additions don't
require a breaking [version](#version) bump.

**Example**

````ts
// Save to localStorage:
const config = renderer.exportConfig();
localStorage.setItem("my-preset", JSON.stringify(config));

// Restore later:
const saved = JSON.parse(localStorage.getItem("my-preset")!);
renderer.importConfig(saved);
````

**See also:**  - [RaeNoiseRenderer.exportConfig](API-RaeNoiseRenderer.exportConfig) to produce a config.
 - [RaeNoiseRenderer.importConfig](API-RaeNoiseRenderer.importConfig) to consume a config.


> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `assets`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L797#L797)_

**Type:** `unknown`

Reserved for future asset manifest (images, videos, LUTs).

### `bindings`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L801#L801)_

**Type:** `unknown`

Reserved for future parameter-binding / expression system.

### `layers`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L791#L791)_

**Type:** [LayerEntry](API-LayerEntry)[]

Ordered layer stack (bottom to top).

### `post`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L799#L799)_

**Type:** `unknown`

Reserved for future [post](#post)-processing pass list.

### `scene`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L793#L793)_

**Type:** `unknown`

Reserved for future [scene](#scene)-level state (background, tone mapping, etc.).

### `timeline`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L795#L795)_

**Type:** `unknown`

Reserved for future [timeline](#timeline) / keyframe data.

### `version`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L789#L789)_

**Type:** `number`

Manifest format [version](#version). Rarely changes — plugin schemas [version](#version) independently.

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L787) · Generated from source. Changes to this page should be made in the repository, not the wiki._
