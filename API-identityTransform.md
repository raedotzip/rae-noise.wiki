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

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/96b9983d3d8574dc5552b38e155f48208f6bc443/packages/core/src/renderer/sceneGraph.ts#L139) · Generated from source. Changes to this page should be made in the repository, not the wiki._
