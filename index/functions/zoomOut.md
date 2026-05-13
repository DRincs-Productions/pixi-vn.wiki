[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / zoomOut

# Function: zoomOut()

> **zoomOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:698](https://github.com/DRincs-Productions/pixi-vn/blob/13d0bb23333eae9222039d18dd7c402a0e08b2a9/src/canvas/functions/canvas-transition.ts#L698)

Remove a image from the canvas with a zoom effect. The image is zoomed out to the center of the canvas.
If there is a/more ticker(s) with the same alias, then the ticker(s) is/are paused.

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`ZoomInOutProps`](../interfaces/ZoomInOutProps.md) = `{}`

The properties of the effect

### priority?

[`UPDATE_PRIORITY`](../../pixi-js/enumerations/UPDATE_PRIORITY.md)

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
