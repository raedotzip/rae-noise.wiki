# RendererConfig

Serializable renderer configuration. Represents the complete state
of all layers, suitable for JSON export/import.

**Example**

```ts
const config = renderer.exportConfig();
localStorage.setItem("my-preset", JSON.stringify(config));

// Later:
const saved = JSON.parse(localStorage.getItem("my-preset")!);
renderer.importConfig(saved);
```

## Properties

### `layers`

**Type:** [Omit](API-Omit)[]

Ordered layer stack (bottom to top), without runtime-only `id` fields.

### `version`

**Type:** `number`

Schema version for forward-compatible migrations.

