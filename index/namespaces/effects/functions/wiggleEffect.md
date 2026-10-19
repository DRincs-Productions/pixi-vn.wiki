[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / wiggleEffect

# Function: wiggleEffect()

> **wiggleEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:297](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/canvas/functions/canvas-effect.ts#L297)

Wiggle the canvas element: a decaying rotation oscillation around its current angle.

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`WiggleEffectProps`](../../../interfaces/WiggleEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
