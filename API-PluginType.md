# PluginType

Plugin type string used to identify which rendering plugin handles a layer.

**Remarks**

The `(string & {})` trick preserves autocomplete for built-in plugin
identifiers (`"noise"`) while still allowing arbitrary third-party
identifiers without widening the union to plain `string`.

**Example**

```ts
// Built-in — autocomplete works:
const type: PluginType = "noise";

// Custom third-party — also valid:
const custom: PluginType = "my-particles";
```

**Type:** [BuiltinPluginType](API-BuiltinPluginType) | `intersection`

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/a50a1f7137fc6082b7279b51fd8c342223a680d2/packages/core/src/types/index.d.ts#L153) · Generated from source. Changes to this page should be made in the repository, not the wiki._
