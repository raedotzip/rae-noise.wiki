# Plugin

Interface implemented by rendering plugins.

A plugin is a self-contained visual module that knows how to render one
type of visual (noise, particles, lines, etc.). The renderer orchestrates
plugins and composites their output; each plugin manages its own shaders,
geometry, and per-frame rendering logic.

## Properties

### `schemaVersion`

**Type:** `number`

Schema version of this plugin's layer config. Bump when you rename,
remove, or change the semantics of a field — the deserializer uses
this to migrate older blobs to the current shape.

### `type`

**Type:** [PluginType](API-PluginType)

Unique plugin type string (e.g., `"noise"`, `"particles"`).
Must match the [LayerBase.plugin](API-LayerBase.plugin) discriminant on layers this plugin owns.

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



