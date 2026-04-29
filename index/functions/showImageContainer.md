[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / showImageContainer

# Function: showImageContainer()

> **showImageContainer**(`alias`, `imageUrls`, `options?`): `Promise`\<[`ImageContainer`](../classes/ImageContainer.md)\>

Defined in: [src/canvas/functions/image-container-utility.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/functions/image-container-utility.ts#L44)

Add a list of images in the container, after that, the images are added and shown in the canvas.

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### imageUrls

`string`[]

The url of the image.

### options?

[`ImageContainerOptions`](../interfaces/ImageContainerOptions.md)\<[`ImageSprite`](../classes/ImageSprite.md)\<[`ImageSpriteMemory`](../interfaces/ImageSpriteMemory.md)\>\>

The options of the image.

## Returns

`Promise`\<[`ImageContainer`](../classes/ImageContainer.md)\>

A promise that is resolved when the image is loaded.

## Example

```typescript
let bunny = showImageContainer("bunny", ["https://pixijs.com/assets/bunny-body.png", "https://pixijs.com/assets/bunny-eyes.png"])
```
