[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / bounceEffect

# Function: bounceEffect()

> **bounceEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:189](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/functions/canvas-effect.ts#L189)

Bounce the canvas element: a one-directional displacement that repeatedly returns to rest, each
bounce shrinking towards rest by [BounceEffectProps.decay](../../../interfaces/DecayingEffectProps.md#decay). Like a dropped ball settling.

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`BounceEffectProps`](../../../interfaces/BounceEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
