[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / swayEffect

# Function: swayEffect()

> **swayEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:364](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/canvas/functions/canvas-effect.ts#L364)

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
