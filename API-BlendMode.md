# BlendMode

Blend modes that control how a layer composites onto the layers beneath it.

- `add` — Additive blending, brightens the result by summing color values.
- `multiply` — Multiplies source and destination, darkening the result.
- `screen` — Inverse multiply, lightens the result (useful for glows).
- `overlay` — Combines multiply and screen depending on base luminance, increasing contrast.

**Type:** `"add"` | `"multiply"` | `"screen"` | `"overlay"`
