[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / showImage

# Function: showImage()

> **showImage**(`alias`, `imageUrl?`, `options?`): `Promise`\<[`ImageSprite`](../classes/ImageSprite.md)\<[`ImageSpriteMemory`](../interfaces/ImageSpriteMemory.md)\>\>

Defined in: [src/canvas/functions/image-utility.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/functions/image-utility.ts#L69)

Add and show a image in the canvas. This function is a combination of [addImage](addImage.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### imageUrl?

`string`

The url of the image.

### options?

[`ImageSpriteOptions`](../interfaces/ImageSpriteOptions.md)

The options of the image.

## Returns

`Promise`\<[`ImageSprite`](../classes/ImageSprite.md)\<[`ImageSpriteMemory`](../interfaces/ImageSpriteMemory.md)\>\>

A promise that is resolved when the image is loaded.

## Throws

when `imageUrl` is not provided and `alias` is not registered in the asset cache.

## Example

```typescript
let bunny1 = showImage("bunny1", "https://pixijs.com/assets/bunny1.png")
Assets.add({ alias: "bunny2", src: "https://pixijs.com/assets/bunny2.png" })
let bunny2 = showImage("bunny2")
```
