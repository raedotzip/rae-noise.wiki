# CompiledLayer

A layer compiled to a format the minimal runtime can replay directly.
Produced by [Backend.compile](API-Backend.compile) at design-time; consumed by the
`rae-noise/runtime` entry point at production-time.

The shape is deliberately opaque to the renderer — each backend decides
what its compiled payload looks like (shader source + uniform table for
noise, vertex buffer + instance data for particles, etc.).

## Properties

### `backend`

**Type:** [BackendType](API-BackendType)

Backend type that produced this layer. The runtime uses it to pick a replayer.

### `blendMode`

**Type:** [BlendMode](API-BlendMode)



### `data`

**Type:** `unknown`

Backend-specific opaque payload (shaders, constants, uniform layout, etc.).

### `exposed`

**Type:** [ExposedParam](API-ExposedParam)[]

Optional list of runtime-writable parameter handles exposed to the consumer.

### `opacity`

**Type:** `number`

Shared compositor state baked at compile time.

### `worldTransform`

**Type:** [WorldTransform](API-WorldTransform)

Optional world transform snapshot, if the scene is fully static.

