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

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/4483b65e9d38926d0d2f07768c1b6dcc736d4be7/packages/core/src/renderer/sceneGraph.ts#L139) · Generated from source. Changes to this page should be made in the repository, not the wiki._
