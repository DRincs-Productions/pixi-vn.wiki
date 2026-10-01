[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / shakeEffect

# Function: shakeEffect()

> **shakeEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:107](https://github.com/DRincs-Productions/pixi-vn/blob/8bb15995b7982f1cefd8ccc6784671108b512ddf/src/canvas/functions/canvas-effect.ts#L107)

Shake the canvas element.
If there is a/more ticker(s) with the same alias, then the ticker(s) is/are paused.

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`ShakeEffectProps`](../../../interfaces/ShakeEffectProps.md) = `{}`

Animation options, matching the `options` of animate function.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker. This parameter sets the ticker's priority.

## Returns

`Promise`\<`string`[] \| `undefined`\>
