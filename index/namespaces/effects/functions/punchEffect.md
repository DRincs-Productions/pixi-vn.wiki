[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / punchEffect

# Function: punchEffect()

> **punchEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:403](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/functions/canvas-effect.ts#L403)

Punch the canvas element: a single fast impulse (position, rotation, or scale) with a strong
attack and a short, slightly overshooting recovery back to rest - unlike every other effect here,
this is a one-shot impact, not a repeated oscillation.

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`PunchEffectProps`](../../../interfaces/PunchEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
