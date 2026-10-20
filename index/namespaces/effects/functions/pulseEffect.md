[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / pulseEffect

# Function: pulseEffect()

> **pulseEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:222](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/canvas/functions/canvas-effect.ts#L222)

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
