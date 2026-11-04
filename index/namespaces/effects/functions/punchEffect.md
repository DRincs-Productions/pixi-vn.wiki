[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / punchEffect

# Function: punchEffect()

> **punchEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:414](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/functions/canvas-effect.ts#L414)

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
