# CompiledLayer

A layer compiled to a format the minimal runtime can replay directly.

Produced by [Plugin.compile](API-Plugin.compile) at design-time; consumed by the
`rae-noise/runtime` entry point at production-time. The shape is
deliberately opaque to the renderer — each plugin decides what its
compiled payload looks like (shader source + uniform table for noise,
vertex buffer + instance data for particles, etc.).

**Example**

```ts
// The noise plugin's compiled data looks like:
{
  plugin: "noise",
  opacity: 1,
  blendMode: "add",
  data: {
    fragSrc: "...",      // final GLSL source
    constants: { ... },  // frozen uniform values
  },
}
```

**See also:**  - [Plugin.compile](API-Plugin.compile) for the design-time → production-time transition.
 - [CompiledScene](API-CompiledScene) for the top-level compiled output.


## Properties

### `blendMode`

**Type:** [BlendMode](API-BlendMode)

Blend mode baked at compile time.

### `data`

**Type:** `unknown`

Plugin-specific opaque payload (shaders, constants, uniform layout, etc.).

### `exposed`

**Type:** [ExposedParam](API-ExposedParam)[]

Optional list of runtime-writable parameter handles exposed to the consumer.

### `opacity`

**Type:** `number`

Shared compositor state baked at compile time.

### `plugin`

**Type:** [PluginType](API-PluginType)

Plugin type that produced this layer. The runtime uses it to pick a replayer.

### `worldTransform`

**Type:** [WorldTransform](API-WorldTransform)

Optional world transform snapshot, if the scene is fully static.

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/0c6c21ca6a091ac55d1b0b83b299fb04bb218fff/packages/core/src/types/index.d.ts#L442) · Generated from source. Changes to this page should be made in the repository, not the wiki._
