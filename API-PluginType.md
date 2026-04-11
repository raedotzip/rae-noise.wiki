# PluginType

Plugin type string used to identify which rendering plugin handles a layer.

**Example**

```ts
// Built-in — autocomplete works:
const type: PluginType = "noise";

// Custom third-party — also valid:
const custom: PluginType = "my-particles";
```

**Type:** [BuiltinPluginType](API-BuiltinPluginType) | `intersection`
