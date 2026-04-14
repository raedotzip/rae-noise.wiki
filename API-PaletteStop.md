# PaletteStop

An RGB color triplet where each channel is a float in the range ``[0, 1]``.

Palette stops define the color ramp that noise values are mapped through.
The noise output (a scalar in ``[0, 1]``) is interpolated linearly across
the stops in order.

**Example**

````ts
const white: PaletteStop = [1, 1, 1];
const red:   PaletteStop = [1, 0, 0];

// A sunset-like palette:
const palette: PaletteStop[] = [
  [0.05, 0.0, 0.15],  // deep purple
  [0.9, 0.3, 0.1],    // orange
  [1.0, 0.85, 0.3],   // yellow
];
````

**Type:** [`number`, `number`, `number`]

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/1fdc66c586b812afe36f9488f6713a0f0aeead5c/packages/core/src/types/index.d.ts#L124) · Generated from source. Changes to this page should be made in the repository, not the wiki._
