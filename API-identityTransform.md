# identityTransform()

Returns a fresh identity [Transform2D](API-Transform2D) — zero position, zero rotation,
unit scale, center anchor. Used as the default when a layer has no explicit
transform.

**Returns** An identity transform: `{ position: [0,0], rotation: 0, scale: [1,1], anchor: [0.5,0.5] }`.

## Signature

```ts
identityTransform(): [Transform2D](API-Transform2D)
```

**Returns:** [Transform2D](API-Transform2D)

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/fe5bb543fcc7b149246201e187ddd9238461ffd1/packages/core/src/renderer/sceneGraph.ts#L139) · Generated from source. Changes to this page should be made in the repository, not the wiki._
