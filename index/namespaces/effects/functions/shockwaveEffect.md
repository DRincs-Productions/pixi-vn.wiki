[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / shockwaveEffect

# Function: shockwaveEffect()

> **shockwaveEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:625](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/functions/canvas-effect.ts#L625)

Shockwave the canvas element: a single radial ripple distortion travels outward from an origin
point and fades ([ShockwaveFilter](https://pixijs.io/filters/docs/ShockwaveFilter.html)) -
a one-shot impact, not a repeated oscillation.

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`ShockwaveEffectProps`](../../../interfaces/ShockwaveEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
