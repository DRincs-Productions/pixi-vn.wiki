[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / swayEffect

# Function: swayEffect()

> **swayEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:353](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/canvas/functions/canvas-effect.ts#L353)

Sway the canvas element: a smooth, optionally combined positional and rotational drift around its
current state - a gentler, slower cousin of [nodEffect](nodEffect.md)/[wiggleEffect](wiggleEffect.md).

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`SwayEffectProps`](../../../interfaces/SwayEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
