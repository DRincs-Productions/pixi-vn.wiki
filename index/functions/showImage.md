[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / showImage

# Function: showImage()

> **showImage**(`alias`, `imageUrl?`, `options?`): `Promise`\<[`ImageSprite`](../classes/ImageSprite.md)\<[`ImageSpriteMemory`](../interfaces/ImageSpriteMemory.md)\>\>

Defined in: [src/canvas/functions/image-utility.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/functions/image-utility.ts#L69)

Add and show a image in the canvas. This function is a combination of [addImage](addImage.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### imageUrl?

`string`

The url of the image. If you have initialized the "asset matrix", you can use the alias of the texture. If you don't provide the URL, then the alias is used as the URL.

### options?

[`ImageSpriteOptions`](../interfaces/ImageSpriteOptions.md)

The options of the image.

## Returns

`Promise`\<[`ImageSprite`](../classes/ImageSprite.md)\<[`ImageSpriteMemory`](../interfaces/ImageSpriteMemory.md)\>\>

This function returns an [ImageSprite](../classes/ImageSprite.md) that you can use to manipulate the component.

## Throws

when `imageUrl` is not provided and `alias` is not registered in the asset cache.

## Example

```ts
let bunny1 = showImage("bunny1", "https://pixijs.com/assets/bunny1.png")
Assets.add({ alias: "bunny2", src: "https://pixijs.com/assets/bunny2.png" })
let bunny2 = showImage("bunny2")
```
