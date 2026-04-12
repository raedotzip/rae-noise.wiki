# ExposedParam

A parameter the user elected to keep adjustable at runtime.

Exposed params become `scene.set(name, value)` calls on the compiled
runtime, allowing consumers to tweak specific values (speed, palette,
opacity) without recompiling the scene.

**Example**

```ts
// A speed parameter exposed for runtime control:
const param: ExposedParam = {
  name: "background-speed",
  path: "speed",
  initial: 0.3,
};
```

## Properties

### `initial`

**Type:** `unknown`

Current value at compile time; the runtime starts from this.

### `name`

**Type:** `string`

Stable name the runtime consumer uses to address the handle.

### `path`

**Type:** `string`

Path into the original layer config (e.g., `"speed"`, `"palette.0"`).

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/a50a1f7137fc6082b7279b51fd8c342223a680d2/packages/core/src/types/index.d.ts#L474) · Generated from source. Changes to this page should be made in the repository, not the wiki._
