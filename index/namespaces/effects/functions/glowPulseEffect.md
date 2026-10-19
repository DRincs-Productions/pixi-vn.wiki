[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / glowPulseEffect

# Function: glowPulseEffect()

> **glowPulseEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:836](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/canvas/functions/canvas-effect.ts#L836)

Pulse a glow on the canvas element: a repeated, decaying outward glow that settles back to no
glow between and after each pulse ([GlowFilter](https://pixijs.io/filters/docs/GlowFilter.html)).

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`GlowPulseEffectProps`](../../../interfaces/GlowPulseEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
