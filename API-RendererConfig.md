# RendererConfig

Serializable renderer configuration. Represents the complete state
of all layers, suitable for JSON export/import.

**Remarks**

Reserved top-level keys (`scene`, `timeline`, `assets`, `post`, `bindings`)
are not implemented yet, but are reserved so future additions don't
require a breaking version bump.

**Example**

```ts
// Save to localStorage:
const config = renderer.exportConfig();
localStorage.setItem("my-preset", JSON.stringify(config));

// Restore later:
const saved = JSON.parse(localStorage.getItem("my-preset")!);
renderer.importConfig(saved);
```

**See also:**  - [RaeNoiseRenderer.exportConfig](API-RaeNoiseRenderer.exportConfig) to produce a config.
 - [RaeNoiseRenderer.importConfig](API-RaeNoiseRenderer.importConfig) to consume a config.


## Properties

### `assets`

**Type:** `unknown`

Reserved for future asset manifest (images, videos, LUTs).

### `bindings`

**Type:** `unknown`

Reserved for future parameter-binding / expression system.

### `layers`

**Type:** [LayerEntry](API-LayerEntry)[]

Ordered layer stack (bottom to top).

### `post`

**Type:** `unknown`

Reserved for future post-processing pass list.

### `scene`

**Type:** `unknown`

Reserved for future scene-level state (background, tone mapping, etc.).

### `timeline`

**Type:** `unknown`

Reserved for future timeline / keyframe data.

### `version`

**Type:** `number`

Manifest format version. Rarely changes — plugin schemas version independently.

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/b5ed2b30072c756d1156d3c86af7437ddc056789/packages/core/src/types/index.d.ts#L787) · Generated from source. Changes to this page should be made in the repository, not the wiki._
