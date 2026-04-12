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

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/fe5bb543fcc7b149246201e187ddd9238461ffd1/packages/core/src/types/index.d.ts#L153) · Generated from source. Changes to this page should be made in the repository, not the wiki._
