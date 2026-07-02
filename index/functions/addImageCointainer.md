[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / addImageCointainer

# Function: addImageCointainer()

> **addImageCointainer**(`alias`, `imageUrls`, `options?`): [`ImageContainer`](../classes/ImageContainer.md)

Defined in: [src/canvas/functions/image-container-utility.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/a12416379d7410c5c0b8d3192fb8a6bcfd036107/src/canvas/functions/image-container-utility.ts#L19)

Add a list of images in the container, after that, the images are added to the canvas.
Is the same that [showImageContainer](showImageContainer.md), but the image is not shown.
If you want to show the container, then you need to use the function [()](../classes/ImageSprite.md#load).

## Parameters

### alias

`string`

is the unique alias of the container. You can use this alias to refer to this container

### imageUrls

`string`[]

is the url of the image. If you don't provide the url, then the alias is used as the url.

### options?

[`ImageContainerOptions`](../interfaces/ImageContainerOptions.md)\<[`ImageSprite`](../classes/ImageSprite.md)\<[`ImageSpriteMemory`](../interfaces/ImageSpriteMemory.md)\>\>

The options of the container.

## Returns

[`ImageContainer`](../classes/ImageContainer.md)

This function returns an [ImageContainer](../classes/ImageContainer.md) that you can use to manipulate the component.

## Example

```ts
let bunny = addImageContainer("bunny", ["https://pixijs.com/assets/bunny-body.png", "https://pixijs.com/assets/bunny-eyes.png"])
await bunny.load()
```
