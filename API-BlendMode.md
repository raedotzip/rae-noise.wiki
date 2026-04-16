# BlendMode

Blend modes that control how a layer composites onto the layers beneath it.

The compositor implements these using WebGL blend state (for add, multiply,
screen) or a custom two-pass shader (for overlay, which needs the
destination color).

| Mode       | Effect                                                            |
|------------|-------------------------------------------------------------------|
| ``add``      | Additive — brightens by summing color values                      |
| ``multiply`` | Darkens — multiplies source and destination colors                |
| ``screen``   | Lightens — inverse of multiply, useful for glows                  |
| ``overlay``  | Contrast boost — combines multiply and screen by luminance        |

**Example**

````ts
renderer.addLayer({ blendMode: "screen", opacity: 0.5 });
````

**Type:** `"add"` | `"multiply"` | `"screen"` | `"overlay"`

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/types/index.d.ts#L74) · Generated from source. Changes to this page should be made in the repository, not the wiki._
