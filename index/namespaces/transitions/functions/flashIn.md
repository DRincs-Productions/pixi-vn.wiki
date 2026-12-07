[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / flashIn

# Function: flashIn()

> **flashIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:1929](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/functions/canvas-transition.ts#L1929)

Show a image in the canvas with a flash effect, with a configurable solid-color overlay (not
limited to a white flash). White reads as a camera/explosion-like flash, black as a blink/cut, and
arbitrary colors work for damage/magic/memory/UI transitions. See [FlashInOutProps](../../../interfaces/FlashInOutProps.md).

If `alias` has no existing component, the new image appears immediately and the overlay fades in
and back out over it. If `alias` already has a component, the *current* content fades up to
`color` first, is swapped for the new content at the exact moment the screen is a solid `color`
(so the content change itself is invisible), and the new content then fades back down from `color`
to normal - see flashReplace.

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

[`FlashInOutProps`](../../../interfaces/FlashInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.
