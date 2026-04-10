# compile()

Compile an in-memory layer stack to a [CompiledScene](API-CompiledScene) the
minimal production runtime can replay. Each backend contributes its
own compiled payload via [Backend.compile](API-Backend.compile); the compiler just
walks the list, assembles shared compositor state, and emits the
envelope. Backend-specific optimization (dead-code elimination,
constant inlining) lives inside each backend's `compile` hook.

Unlike the full renderer, a compiled scene has no notion of the
backend registry, no shader builders, no defaults, and no
validation — everything is either baked into `fragSrc` or stored
as a constant in `data`.

## Signature

```ts
compile(layers: [NoiseLayerConfig](API-NoiseLayerConfig)[], backends: [Map](API-Map)): [CompiledScene](API-CompiledScene)
```

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `layers` | [NoiseLayerConfig](API-NoiseLayerConfig)[] |  |
| `backends` | [Map](API-Map) |  |

**Returns:** [CompiledScene](API-CompiledScene)
