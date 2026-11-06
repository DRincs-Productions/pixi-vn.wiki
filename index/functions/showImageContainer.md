[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / showImageContainer

# Function: showImageContainer()

> **showImageContainer**(`alias`, `imageUrls`, `options?`): `Promise`\<[`ImageContainer`](../classes/ImageContainer.md)\>

Defined in: [src/canvas/functions/image-container-utility.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/0aa04f4766a2fbdd0413f263bd6b541baffd35d0/src/canvas/functions/image-container-utility.ts#L50)

Add a list of images in the container, after that, the images are added and shown in the canvas.

## Parameters

### alias

`string`

The unique alias of the container. You can use this alias to refer to this container

### imageUrls

`string`[]

The url of the image.

### options?

[`ImageContainerOptions`](../interfaces/ImageContainerOptions.md)\<[`ImageSprite`](../classes/ImageSprite.md)\<[`ImageSpriteMemory`](../interfaces/ImageSpriteMemory.md)\>\>

The options of the container.

## Returns

`Promise`\<[`ImageContainer`](../classes/ImageContainer.md)\>

This function returns an [ImageContainer](../classes/ImageContainer.md) that you can use to manipulate the component.

## Example

```ts
Assets.add({ alias: "bunny-body", src: "https://pixijs.com/assets/bunny-body.png" });
Assets.add({ alias: "bunny-eyes", src: "https://pixijs.com/assets/bunny-eyes.png" });

const bunny = await showImageContainer("bunny", ["bunny-body", "bunny-eyes"]);
```
