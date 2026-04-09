# Backend

Interface that all rendering backends must implement.
Each backend owns its own shaders, geometry, and per-frame rendering logic.

## Properties

### `type`

**Type:** [BackendType](API-BackendType)

Unique backend type string (e.g., `"noise"`).

### `destroy`

**Type:** unknown



### `init`

**Type:** unknown



### `needsRecompile`

**Type:** unknown



### `recompile`

**Type:** unknown



### `removeLayer`

**Type:** unknown



### `render`

**Type:** unknown



