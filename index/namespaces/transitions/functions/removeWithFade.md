[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / removeWithFade

# Function: removeWithFade()

> **removeWithFade**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:733](https://github.com/DRincs-Productions/pixi-vn/blob/43f6f577a2dc95416c95d399f3371b5dbd45ca70/src/canvas/functions/canvas-transition.ts#L733)

Remove a image from the canvas with a fade effect.
Fade effect is a effect that the image is removed with a fade out.
This function is equivalent to [removeWithDissolve](removeWithDissolve.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`ShowWithFadeTransitionProps`](../../../interfaces/ShowWithFadeTransitionProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
