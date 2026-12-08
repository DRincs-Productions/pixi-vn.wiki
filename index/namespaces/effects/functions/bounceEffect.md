[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / bounceEffect

# Function: bounceEffect()

> **bounceEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:178](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/canvas/functions/canvas-effect.ts#L178)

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
