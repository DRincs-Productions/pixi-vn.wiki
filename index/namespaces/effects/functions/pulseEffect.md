[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / pulseEffect

# Function: pulseEffect()

> **pulseEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:222](https://github.com/DRincs-Productions/pixi-vn/blob/a3053a596d52534859cb1021678da3281872a079/src/canvas/functions/canvas-effect.ts#L222)

Pulse the canvas element: a repeated, decaying scale bump away from its current scale and back.

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`PulseEffectProps`](../../../interfaces/PulseEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
