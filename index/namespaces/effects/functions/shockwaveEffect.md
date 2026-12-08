[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / shockwaveEffect

# Function: shockwaveEffect()

> **shockwaveEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:572](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/canvas/functions/canvas-effect.ts#L572)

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
