[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / blurPulseEffect

# Function: blurPulseEffect()

> **blurPulseEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:698](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/functions/canvas-effect.ts#L698)

Pulse a blur on the canvas element: a repeated, decaying blur bump that settles back to no blur
between and after each pulse ([BlurFilter](https://pixijs.io/filters/docs/BlurFilter.html)).

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`BlurPulseEffectProps`](../../../interfaces/BlurPulseEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
