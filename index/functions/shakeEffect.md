[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / shakeEffect

# Function: shakeEffect()

> **shakeEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/c708d2205603d38b8ada39cda8d0abac41e9a67f/src/canvas/functions/canvas-effect.ts#L13)

Shake the canvas element.
If there is a/more ticker(s) with the same alias, then the ticker(s) is/are paused.

## Parameters

### alias

`string`

### options?

[`ShakeEffectProps`](../interfaces/ShakeEffectProps.md) = `{}`

### priority?

`UPDATE_PRIORITY`

## Returns

`Promise`\<`string`[] \| `undefined`\>
