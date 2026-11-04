[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / hopEffect

# Function: hopEffect()

> **hopEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:258](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/functions/canvas-effect.ts#L258)

Hop the canvas element: one deliberate displacement-and-return, optionally followed by smaller,
decaying secondary hops.

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`HopEffectProps`](../../../interfaces/HopEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
