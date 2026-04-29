[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / RenderableGCSystemOptions

# ~~Interface: RenderableGCSystemOptions~~

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/RenderableGCSystem.d.ts:15

Options for the [RenderableGCSystem](../classes/RenderableGCSystem.md).

## Advanced

## Deprecated

since 8.15.0

## Properties

### ~~renderableGCActive~~

> **renderableGCActive**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/RenderableGCSystem.d.ts:20

If set to true, this will enable the garbage collector on the renderables.

***

### ~~renderableGCFrequency~~

> **renderableGCFrequency**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/RenderableGCSystem.d.ts:30

Frames between two garbage collections.

#### Default

```ts
600
```

***

### ~~renderableGCMaxUnusedTime~~

> **renderableGCMaxUnusedTime**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/RenderableGCSystem.d.ts:25

The maximum idle frames before a texture is destroyed by garbage collection.

#### Default

```ts
60 * 60
```
