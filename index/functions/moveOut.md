[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / moveOut

# Function: moveOut()

> **moveOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:485](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/canvas/functions/canvas-transition.ts#L485)

Remove a image from the canvas with a move effect. The image is moved from the x and y position of the image to outside the canvas.
If there is a/more ticker(s) with the same alias, then the ticker(s) is/are paused.

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`MoveInOutProps`](../interfaces/MoveInOutProps.md) = `{}`

The properties of the effect

### priority?

[`UPDATE_PRIORITY`](../../pixi-js/enumerations/UPDATE_PRIORITY.md)

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
