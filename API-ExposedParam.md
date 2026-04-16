# ExposedParam

> **Interface** · API Reference

A parameter the user elected to keep adjustable at runtime.

Exposed params become ``scene.set(name, value)`` calls on the compiled
runtime, allowing consumers to tweak specific values (speed, palette,
opacity) without recompiling the scene.

**Example**

````ts
// A speed parameter exposed for runtime control:
const param: ExposedParam = {
  name: "background-speed",
  path: "speed",
  initial: 0.3,
};
````

> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `initial`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L480#L480)_

**Type:** `unknown`

Current value at compile time; the runtime starts from this.

### `name`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L476#L476)_

**Type:** `string`

Stable [name](#name) the runtime consumer uses to address the handle.

### `path`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L478#L478)_

**Type:** `string`

Path into the original layer config (e.g., ``"speed"``, ``"palette.0"``).

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L474) · Generated from source. Changes to this page should be made in the repository, not the wiki._
