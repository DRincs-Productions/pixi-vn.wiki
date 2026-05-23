[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / removeWithFade

# Function: removeWithFade()

> **removeWithFade**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:336](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/canvas/functions/canvas-transition.ts#L336)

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

[`UPDATE_PRIORITY`](../../pixi-js/enumerations/UPDATE_PRIORITY.md)

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
