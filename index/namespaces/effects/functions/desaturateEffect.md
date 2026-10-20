[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / desaturateEffect

# Function: desaturateEffect()

> **desaturateEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:800](https://github.com/DRincs-Productions/pixi-vn/blob/5fbc7900f9e0a0c0af061a2b8122cc78ed3425f1/src/canvas/functions/canvas-effect.ts#L800)

Desaturate the canvas element: color drains out to [DesaturateEffectProps.amount](../../../interfaces/DesaturateEffectProps.md#amount) and
recovers back to normal - a single dip, not a repeated oscillation
([AdjustmentFilter](https://pixijs.io/filters/docs/AdjustmentFilter.html)).

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`DesaturateEffectProps`](../../../interfaces/DesaturateEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
