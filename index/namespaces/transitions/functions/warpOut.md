[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / warpOut

# Function: warpOut()

> **warpOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:2681](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/functions/canvas-transition.ts#L2681)

Remove a image from the canvas with a warp effect: the image streaks away in a radial zoom blur
before being removed. See [warpIn](warpIn.md) and [WarpInOutProps](../../../interfaces/WarpInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`WarpInOutProps`](../../../interfaces/WarpInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
