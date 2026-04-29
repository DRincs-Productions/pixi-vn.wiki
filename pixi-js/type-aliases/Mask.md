[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / Mask

# Type Alias: Mask

> **Mask** = `number` \| [`Container`](../classes/Container.md) \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:56

The Mask type represents different ways to mask a display object.
- A number represents a mask ID.
- A Container represents a mask object, such as a Graphics or Sprite.
- null indicates that no mask is applied.

## Example

```ts
// Using a Container as a mask
const maskContainer: Mask = new Graphics();
// Using a mask ID
const maskId: Mask = 123;
// No mask applied
const noMask: Mask = null;
```

## Standard
