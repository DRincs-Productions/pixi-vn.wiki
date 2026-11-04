[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / nodEffect

# Function: nodEffect()

> **nodEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:327](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/functions/canvas-effect.ts#L327)

Nod the canvas element: a decaying positional oscillation along one axis.

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`NodEffectProps`](../../../interfaces/NodEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
