[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / addImageCointainer

# Function: addImageCointainer()

> **addImageCointainer**(`alias`, `imageUrls`, `options?`): [`ImageContainer`](../classes/ImageContainer.md)

Defined in: [src/canvas/functions/image-container-utility.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/functions/image-container-utility.ts#L19)

Add a list of images in the container, after that, the images are added to the canvas.
Is the same that [showImageContainer](showImageContainer.md), but the image is not shown.
If you want to show the image, then you need to use the function [()](../classes/ImageSprite.md#load).

## Parameters

### alias

`string`

is the unique alias of the image. You can use this alias to refer to this image

### imageUrls

`string`[]

is the url of the image. If you don't provide the url, then the alias is used as the url.

### options?

[`ImageContainerOptions`](../interfaces/ImageContainerOptions.md)\<[`ImageSprite`](../classes/ImageSprite.md)\<[`ImageSpriteMemory`](../interfaces/ImageSpriteMemory.md)\>\>

The options of the image.

## Returns

[`ImageContainer`](../classes/ImageContainer.md)

the container of the image.

## Example

```typescript
let bunny = addImageContainer("bunny", ["https://pixijs.com/assets/bunny-body.png", "https://pixijs.com/assets/bunny-eyes.png"])
await bunny.load()
```
