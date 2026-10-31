[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / flashOut

# Function: flashOut()

> **flashOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:2134](https://github.com/DRincs-Productions/pixi-vn/blob/43f6f577a2dc95416c95d399f3371b5dbd45ca70/src/canvas/functions/canvas-transition.ts#L2134)

Remove a image from the canvas with a flash effect: a configurable solid-color overlay fades up to
`color` and back down to normal, and the image is removed the instant that finishes - the removal
itself is a hard cut, never an additional fade/dissolve. See [flashIn](flashIn.md) and
[FlashInOutProps](../../../interfaces/FlashInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`FlashInOutProps`](../../../interfaces/FlashInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
