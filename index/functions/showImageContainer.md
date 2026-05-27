[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / showImageContainer

# Function: showImageContainer()

> **showImageContainer**(`alias`, `imageUrls`, `options?`): `Promise`\<[`ImageContainer`](../classes/ImageContainer.md)\>

Defined in: [src/canvas/functions/image-container-utility.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/6a601da19e06d06e2e0428f9a91b48a739a35ed2/src/canvas/functions/image-container-utility.ts#L44)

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
