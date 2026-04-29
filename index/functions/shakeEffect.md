[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../index.md) / [index](../index.md) / shakeEffect

# Function: shakeEffect()

> **shakeEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/ed26ba365faaaa79122cf1967226d30e2adc2ddb/src/canvas/functions/canvas-effect.ts#L13)

Shake the canvas element.
If there is a/more ticker(s) with the same alias, then the ticker(s) is/are paused.

## Parameters

### alias

`string`

### options?

[`ShakeEffectProps`](../interfaces/ShakeEffectProps.md) = `{}`

### priority?

[`UPDATE_PRIORITY`](../../pixi-js/enumerations/UPDATE_PRIORITY.md)

## Returns

`Promise`\<`string`[] \| `undefined`\>
