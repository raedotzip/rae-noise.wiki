# CompiledLayer

> **Interface** · API Reference

A layer compiled to a format the minimal runtime can replay directly.

Produced by [Plugin.compile](API-Plugin.compile) at design-time; consumed by the
``rae-noise/runtime`` entry point at production-time. The shape is
deliberately opaque to the renderer — each [plugin](#plugin) decides what its
compiled payload looks like (shader source + uniform table for noise,
vertex buffer + instance [data](#data) for particles, etc.).

**Example**

````ts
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
````

**See also:**  - [Plugin.compile](API-Plugin.compile) for the design-time → production-time transition.
 - [CompiledScene](API-CompiledScene) for the top-level compiled output.


> **On this page**
>
> - [Other](#other)

## API

<details>
<summary><strong>Other</strong></summary>

### `blendMode`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L448#L448)_

**Type:** [BlendMode](API-BlendMode)

Blend mode baked at compile time.

### `data`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L450#L450)_

**Type:** `unknown`

Plugin-specific opaque payload (shaders, constants, uniform layout, etc.).

### `exposed`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L454#L454)_

**Type:** [ExposedParam](API-ExposedParam)[]

Optional list of runtime-writable parameter handles [exposed](#exposed) to the consumer.

### `opacity`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L446#L446)_

**Type:** `number`

Shared compositor state baked at compile time.

### `plugin`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L444#L444)_

**Type:** [PluginType](API-PluginType)

Plugin type that produced this layer. The runtime uses it to pick a replayer.

### `worldTransform`

_[Source](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L452#L452)_

**Type:** [WorldTransform](API-WorldTransform)

Optional world transform snapshot, if the scene is fully static.

</details>

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L442) · Generated from source. Changes to this page should be made in the repository, not the wiki._
