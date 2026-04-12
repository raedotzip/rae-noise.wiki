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

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/96b9983d3d8574dc5552b38e155f48208f6bc443/packages/core/src/types/index.d.ts#L153) · Generated from source. Changes to this page should be made in the repository, not the wiki._
