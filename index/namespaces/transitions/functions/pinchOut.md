[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / pinchOut

# Function: pinchOut()

> **pinchOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:3212](https://github.com/DRincs-Productions/pixi-vn/blob/a271a0f2a35e2155f1180e6c0914dffe71bc855f/src/canvas/functions/canvas-transition.ts#L3212)

Remove a image from the canvas with a pinch effect: the image is sucked into a single point (or
puffs out with `mode: "bulge"`) and removed. See [pinchIn](pinchIn.md) and [PinchInOutProps](../../../interfaces/PinchInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`PinchInOutProps`](../../../interfaces/PinchInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
