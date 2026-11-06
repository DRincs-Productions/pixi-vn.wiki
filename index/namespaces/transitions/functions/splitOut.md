[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / splitOut

# Function: splitOut()

> **splitOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:1734](https://github.com/DRincs-Productions/pixi-vn/blob/0aa04f4766a2fbdd0413f263bd6b541baffd35d0/src/canvas/functions/canvas-transition.ts#L1734)

Remove a image from the canvas with a split effect: two mask panels retract apart toward the
edges to progressively conceal the image. With `direction: "outward"`, the visible region
shrinks from the edges towards the split line. See [splitIn](splitIn.md) and [SplitInOutProps](../../../interfaces/SplitInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`SplitInOutProps`](../../../interfaces/SplitInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
