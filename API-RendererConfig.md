# RendererConfig

Serializable renderer configuration. Represents the complete state
of all layers, suitable for JSON export/import.

Reserved top-level keys: `scene`, `timeline`, `assets`, `post`,
`bindings` — these are not implemented yet, but are reserved so future
additions aren't breaking changes.

**Example**

```ts
const config = renderer.exportConfig();
localStorage.setItem("my-preset", JSON.stringify(config));

// Later:
const saved = JSON.parse(localStorage.getItem("my-preset")!);
renderer.importConfig(saved);
```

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

Manifest format version. Rarely changes — backend schemas version independently.

