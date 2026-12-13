[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / rippleOut

# Function: rippleOut()

> **rippleOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:3049](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/functions/canvas-transition.ts#L3049)

Remove a image from the canvas with a ripple effect: a ring of water-like distortion spreads over
the image as it fades out and is removed. See [rippleIn](rippleIn.md) and [RippleInOutProps](../../../interfaces/RippleInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`RippleInOutProps`](../../../interfaces/RippleInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
