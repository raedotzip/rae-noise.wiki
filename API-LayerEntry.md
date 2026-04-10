# LayerEntry

Manifest envelope for a single layer in an exported config. The envelope
holds the shared compositor/scene-graph fields; the backend-specific
payload lives inside the opaque `data` blob, owned by the backend's
[Backend.serialize](API-Backend.serialize) / [Backend.deserialize](API-Backend.deserialize) pair.

This shape lets the serializer stay backend-agnostic: adding a new
backend doesn't require any changes to config or serializer code.

## Properties

### `backend`

**Type:** [BackendType](API-BackendType)

Backend type string. Used to look up the correct (de)serializer.

### `blendMode`

**Type:** [BlendMode](API-BlendMode)

Compositor blend mode.

### `bv`

**Type:** `number`

Backend schema version the `data` blob was written under.

### `data`

**Type:** `unknown`

Backend-specific payload, opaque to the serializer.

### `id`

**Type:** `string`

Layer id at export time. Preserved so parent references in
[parent](API-parent) round-trip correctly. The renderer allocates fresh
ids on import and remaps parents via an old-id → new-id table.

### `name`

**Type:** `string`

Human-readable name for the layer UI.

### `opacity`

**Type:** `number`

Compositor opacity `[0, 1]`.

### `parent`

**Type:** `string` | `null`

Parent layer id for scene-graph transform inheritance.

### `transform`

**Type:** [Transform2D](API-Transform2D)

Local 2D transform; omitted if identity.

### `visible`

**Type:** `boolean`

Whether this layer is rendered.

