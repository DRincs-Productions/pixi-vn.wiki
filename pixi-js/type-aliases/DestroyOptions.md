[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / DestroyOptions

# Type Alias: DestroyOptions

> **DestroyOptions** = [`TypeOrBool`](TypeOrBool.md)\<[`BaseDestroyOptions`](../interfaces/BaseDestroyOptions.md) & [`ContextDestroyOptions`](../interfaces/ContextDestroyOptions.md) & [`TextureDestroyOptions`](../interfaces/TextureDestroyOptions.md) & [`TextDestroyOptions`](../interfaces/TextDestroyOptions.md)\>

Defined in: node\_modules/pixi.js/lib/scene/container/destroyTypes.d.ts:155

Options for destroying a container and its resources.
Combines all destroy options into a single configuration object.

## Example

```ts
// Destroy the container and all its children, including textures and styles
container.destroy({
    children: true,
    texture: true,
    textureSource: true,
    context: true,
    style: true
});
```

## Standard
