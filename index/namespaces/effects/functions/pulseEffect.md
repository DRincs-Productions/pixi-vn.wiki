[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / pulseEffect

# Function: pulseEffect()

> **pulseEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:224](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/functions/canvas-effect.ts#L224)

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
