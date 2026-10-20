[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / removeWithFade

# Function: removeWithFade()

> **removeWithFade**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:325](https://github.com/DRincs-Productions/pixi-vn/blob/9b7bc9891b24747f473d7531e803a2f85e947822/src/canvas/functions/canvas-transition.ts#L325)

Remove a image from the canvas with a fade effect.
Fade effect is a effect that the image is removed with a fade out.
This function is equivalent to [removeWithDissolve](removeWithDissolve.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`ShowWithFadeTransitionProps`](../interfaces/ShowWithFadeTransitionProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
