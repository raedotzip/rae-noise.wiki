# compile()

> **Function** · API Reference

Compile an in-memory layer stack to a [CompiledScene](API-CompiledScene).

Walks all visible layers, delegates to each plugin's [Plugin.compile](API-Plugin.compile)
hook, and assembles the results into a versioned envelope. Plugin-specific
optimization (dead-code elimination, constant inlining) lives inside each
plugin's ``compile`` method.

**Returns** A compiled scene ready for the production runtime.

**Example**

````ts
// Usually called indirectly via renderer.compile():
const scene = renderer.compile();

// Or directly if you have layers and plugins:
import { compile } from "rae-noise";
const scene = compile(layers, plugins);
````

## Signature

```ts
compile(layers: [NoiseLayerConfig](API-NoiseLayerConfig)[], plugins: [Map](API-Map)): [CompiledScene](API-CompiledScene)
```

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `layers` | [NoiseLayerConfig](API-NoiseLayerConfig)[] | The ordered layer stack (bottom to top). |
| `plugins` | [Map](API-Map) | Registry of rendering plugins, keyed by plugin type. |

**Returns:** [CompiledScene](API-CompiledScene)

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/compiler/compile.ts#L69) · Generated from source. Changes to this page should be made in the repository, not the wiki._
