[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / blurOut

# Function: blurOut()

> **blurOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:1898](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/functions/canvas-transition.ts#L1898)

Remove a image from the canvas with a blur effect: the image blurs out of focus before being
removed. See [blurIn](blurIn.md) and [BlurInOutProps](../../../interfaces/BlurInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`BlurInOutProps`](../../../interfaces/BlurInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
