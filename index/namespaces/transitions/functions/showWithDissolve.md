[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / showWithDissolve

# Function: showWithDissolve()

> **showWithDissolve**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:529](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/canvas/functions/canvas-transition.ts#L529)

Show a image in the canvas with a disolve effect.
Disolve effect is a effect that the image is shown with a fade in.
If exist a image with the same alias, then the image is replaced and the first image is removed after the effect is done.

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### component?

`TComponent`

The imageUrl, array of imageUrl or the canvas component. If imageUrl is a video, then the [VideoSprite](../../../classes/VideoSprite.md) is added to the canvas.
If imageUrl is an array, then the [ImageContainer](../../../classes/ImageContainer.md) is added to the canvas.
If you don't provide the component, then the alias is used as the url.

### props?

[`ShowWithDissolveTransitionProps`](../../../interfaces/ShowWithDissolveTransitionProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.
