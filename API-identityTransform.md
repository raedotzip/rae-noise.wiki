# identityTransform()

> **Function** · API Reference

Returns a fresh identity [Transform2D](API-Transform2D) — zero position, zero rotation,
unit scale, center anchor. Used as the default when a layer has no explicit
transform.

**Returns** An identity transform: ``{ position: [0,0], rotation: 0, scale: [1,1], anchor: [0.5,0.5] }``.

## Signature

```ts
identityTransform(): [Transform2D](API-Transform2D)
```

**Returns:** [Transform2D](API-Transform2D)

---

_[Edit this page](https://github.com/raedotzip/rae-noise/blob/60989f8132a28c03a4ecad7008e3e14162b34854/packages/core/src/renderer/sceneGraph.ts#L139) · Generated from source. Changes to this page should be made in the repository, not the wiki._
