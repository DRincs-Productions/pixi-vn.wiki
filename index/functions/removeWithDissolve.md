[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / removeWithDissolve

# Function: removeWithDissolve()

> **removeWithDissolve**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:197](https://github.com/DRincs-Productions/pixi-vn/blob/a78981eca078f6e0d4aca1b04858adf515a77821/src/canvas/functions/canvas-transition.ts#L197)

Remove a image from the canvas with a disolve effect.
Disolve effect is a effect that the image is removed with a fade out.
This function is equivalent to [removeWithFade](removeWithFade.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`ShowWithDissolveTransitionProps`](../interfaces/ShowWithDissolveTransitionProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
