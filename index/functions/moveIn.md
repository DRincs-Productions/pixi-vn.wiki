[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / moveIn

# Function: moveIn()

> **moveIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:350](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/functions/canvas-transition.ts#L350)

Show a image in the canvas with a move effect. The image is moved from outside the canvas to the x and y position of the image.
If there is a/more ticker(s) with the same alias, then the ticker(s) is/are paused.

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### component?

`TComponent`

The imageUrl, array of imageUrl or the canvas component. If imageUrl is a video, then the [VideoSprite](../classes/VideoSprite.md) is added to the canvas.
If imageUrl is an array, then the [ImageContainer](../classes/ImageContainer.md) is added to the canvas.
If you don't provide the component, then the alias is used as the url.

### props?

[`MoveInOutProps`](../interfaces/MoveInOutProps.md) & `object` = `{}`

The properties of the effect

### priority?

[`UPDATE_PRIORITY`](../../pixi-js/enumerations/UPDATE_PRIORITY.md)

The priority of the effect

## Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.
