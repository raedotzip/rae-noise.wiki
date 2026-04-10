# Backend

Interface that all rendering backends must implement.
Each backend owns its own shaders, geometry, per-frame rendering logic,
AND its own config schema (serialize/deserialize) and compiled output
(compile). This makes backends the unit of schema ownership: adding a
new visual type is one new file with zero changes to shared code.

## Properties

### `schemaVersion`

**Type:** `number`

Schema version of this backend's layer config. Bump when you rename,
remove, or change the semantics of a field — the deserializer uses
this to migrate older blobs to the current shape.

### `type`

**Type:** [BackendType](API-BackendType)

Unique backend type string (e.g., `"noise"`).

### `compile`

**Type:** unknown



### `deserialize`

**Type:** unknown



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



### `serialize`

**Type:** unknown



