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
