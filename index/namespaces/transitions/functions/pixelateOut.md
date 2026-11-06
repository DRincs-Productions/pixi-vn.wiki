[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / pixelateOut

# Function: pixelateOut()

> **pixelateOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:1981](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/canvas/functions/canvas-transition.ts#L1981)

Remove a image from the canvas with a pixelate effect: the image pixelates before being removed.
See [pixelateIn](pixelateIn.md) and [PixelateInOutProps](../../../interfaces/PixelateInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`PixelateInOutProps`](../../../interfaces/PixelateInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
