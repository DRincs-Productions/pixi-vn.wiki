[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / hopEffect

# Function: hopEffect()

> **hopEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:247](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/functions/canvas-effect.ts#L247)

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
