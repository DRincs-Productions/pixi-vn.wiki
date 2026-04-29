[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / pushOut

# Function: pushOut()

> **pushOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:897](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/functions/canvas-transition.ts#L897)

Remove a image from the canvas with a push effect. The image is pushed out to the outside of the canvas.
If there is a/more ticker(s) with the same alias, then the ticker(s) is/are paused.

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`PushInOutProps`](../interfaces/PushInOutProps.md) = `...`

The properties of the effect

### priority?

[`UPDATE_PRIORITY`](../../pixi-js/enumerations/UPDATE_PRIORITY.md)

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
