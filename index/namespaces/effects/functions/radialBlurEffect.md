[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / radialBlurEffect

# Function: radialBlurEffect()

> **radialBlurEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:639](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/functions/canvas-effect.ts#L639)

Radially blur the canvas element: a decaying burst of zoom-blur radiating from an origin point,
settling back to no blur between and after each burst
([ZoomBlurFilter](https://pixijs.io/filters/docs/ZoomBlurFilter.html)).

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`RadialBlurEffectProps`](../../../interfaces/RadialBlurEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
