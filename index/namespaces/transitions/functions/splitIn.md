[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / splitIn

# Function: splitIn()

> **splitIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:1651](https://github.com/DRincs-Productions/pixi-vn/blob/01c19cb44b4fa752732f57adb6dcaeb57137ec72/src/canvas/functions/canvas-transition.ts#L1651)

Show a image in the canvas with a split effect: two mask panels slide together from the edges to
progressively reveal the image, meeting at the split line once fully shown. With
`direction: "outward"`, the reveal grows from the split line towards the edges instead.
During replacement, the old component's conceal follows the new component's reveal.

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

[`SplitInOutProps`](../../../interfaces/SplitInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.
