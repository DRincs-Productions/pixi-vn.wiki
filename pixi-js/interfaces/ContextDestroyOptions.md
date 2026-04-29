[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ContextDestroyOptions

# Interface: ContextDestroyOptions

Defined in: node\_modules/pixi.js/lib/scene/container/destroyTypes.d.ts:101

Options when destroying a graphics context.
Controls the cleanup of graphics-specific resources.

## Example

```ts
// Basic context cleanup
graphics.destroy({
    context: true
});

// Full graphics cleanup
graphics.destroy({
    context: true,
    texture: true,
    textureSource: true
});
```

## See

 - [Graphics#destroy](../classes/Graphics.md#destroy) For graphics destruction
 - [DestroyOptions](../type-aliases/DestroyOptions.md) For all destroy options

## Standard

## Properties

### context?

> `optional` **context?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/destroyTypes.d.ts:110

Whether to destroy the graphics context associated with the graphics object.

#### Default

```ts
false
```

#### Example

```js
graphics.destroy({ context: true });
```
