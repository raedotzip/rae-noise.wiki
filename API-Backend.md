# Backend

Interface implemented by rendering backends.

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



